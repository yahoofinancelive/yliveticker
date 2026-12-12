# Stream timestamps, reconnects, and database records

yliveticker reads Yahoo Finance’s unofficial WebSocket feed. Yahoo may change
or remove the endpoint, and updates can arrive late, arrive out of order, or
stop even during regular market hours. yliveticker makes no promises about feed
availability, timeliness, accuracy, completeness, or continued compatibility.

## Timestamps and delays

- **Quote time (`timestamp`)** is the event time supplied by Yahoo, in Unix
  milliseconds. All five sinks use this time for price and volume records.
- **Receipt time (`_received_at_ns`)** is the collector’s local wall-clock time
  in Unix nanoseconds, captured when the WebSocket client handles the incoming
  message, before decoding and queueing the callback. Set
  `include_receipt_time=True` to include it in callback dictionaries. The
  Compose collector enables this option. For callers that omit it, the InfluxDB
  sink timestamps `ticker_ingest` at entry to its `on_ticker` callback.
- **Observed lag** at receipt is `_received_at_ns / 1_000_000 - timestamp`, in
  milliseconds. The value combines the age of Yahoo’s quote with any delivery
  delay and clock skew. An older snapshot can arrive on a healthy connection,
  and clock skew can give a negative result.

Grafana plots prices by quote time and counts persisted receipts by receipt
time. Receipt age measures seconds since the most recent message. Newest quote
age measures seconds since the greatest Yahoo timestamp seen for that symbol
since collector startup. If a freshly received message carries an older
timestamp, receipt age drops while newest quote age continues to increase.
See the [Grafana quickstart](../docker/README.md).

## Reconnect behavior

Each WebSocket connection retries independently when its socket loop ends,
including after a connection error or a clean remote close. `reconnect` sets the
wait before the next attempt in seconds. The default is `5`, and `0` disables
automatic retries. When a socket opens, the client sends that connection’s
current desired symbol list. Yahoo provides no subscription acknowledgement.
Check per-symbol receipt counts in `client.diagnostics` for observed updates.

The client has no replay or backfill for missed updates. Any snapshot received
after a reconnect keeps the timestamp Yahoo attached to it. `close()` stops the
pool and interrupts reconnect waits. The async client uses the same pool.
Database write retries are independent of WebSocket reconnects. Sinks retry
failed batches from a bounded in-memory buffer with exponential backoff. A
process crash can lose buffered records, and a retry can duplicate writes.
See [database sinks](../README.md#database-sinks) for buffer and shutdown options.

## Sample records by sink

The examples use the same illustrative tick. The quote time is
`2025-12-01T14:30:00.123Z` and the receipt time is `2025-12-01T14:30:01.375500Z`.

```json
{
  "id": "AAPL",
  "currency": "USD",
  "price": 150.25,
  "timestamp": 1764599400123,
  "dayVolume": 1000000,
  "marketHours": 1,
  "_received_at_ns": 1764599401375500000
}
```

`volume` is Yahoo’s cumulative session volume (`dayVolume`). A zero can indicate
that volume is unavailable. InfluxDB omits unavailable volume and writes
`volume_available=0`. The other four sinks write the supplied value, including
zero. Only the InfluxDB tick record stores the quote currency when supplied.

### InfluxDB 2

The sink writes two points per message. `ticker` contains the quote, and
`ticker_ingest` contains the receipt. Both line-protocol timestamps are in Unix
nanoseconds. The quote timestamp still has only millisecond precision.

```text
ticker,currency=USD,id=AAPL market_hours=1i,price=150.25,volume=1000000,volume_available=1i 1764599400123000000
ticker_ingest,id=AAPL count=1i 1764599401375500000
```

### TimescaleDB

The default `tickers` table stores a `TIMESTAMPTZ` in `time`. The row below
shows that instant in UTC. PostgreSQL displays it in the session’s timezone.

```csv
time,symbol,price,volume
2025-12-01T14:30:00.123Z,AAPL,150.25,1000000
```

### ClickHouse

The default `tickers` table stores `time` as `DateTime64(3, 'UTC')`.

```csv
time,symbol,price,volume
2025-12-01T14:30:00.123Z,AAPL,150.25,1000000
```

### QuestDB

The default `tickers` table receives `id` as a symbol and the event time as
the designated timestamp, sent in Unix nanoseconds over line protocol. The row
below uses the `timestamp` column name of an automatically created table.

```csv
timestamp,id,price,volume
2025-12-01T14:30:00.123Z,AAPL,150.25,1000000
```

### Amazon Timestream

The sink sends this multi-measure record to the configured database and table.
Timestream’s write API represents numeric values as strings with explicit types.

```json
{
  "Dimensions": [{"Name": "symbol", "Value": "AAPL"}],
  "MeasureName": "ticker_data",
  "MeasureValueType": "MULTI",
  "MeasureValues": [
    {"Name": "price", "Value": "150.25", "Type": "DOUBLE"},
    {"Name": "volume", "Value": "1000000", "Type": "DOUBLE"}
  ],
  "Time": "1764599400123",
  "TimeUnit": "MILLISECONDS"
}
```
