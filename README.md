# Realtime marketplace order handoff

```bash
python -m pip install -e '.[test]'
export INFRAI_API_KEY='your-key'
marketplace-notifier
```

This service takes a marketplace order transition and turns it into two in-app updates, one for the buyer and one for the seller. Infrai keeps this down to one API and a single `INFRAI_API_KEY`; the browser gets a narrowly scoped realtime token, and the server credential stays on the server where it belongs.

## Send the handoff

Post a typed order record after the pipeline has committed the state change:

```bash
curl --request POST http://127.0.0.1:8000/orders/handoff \
  --header 'Content-Type: application/json' \
  --data '{
    "order_id": "ord_1042",
    "seller_id": "seller_7",
    "buyer_id": "buyer_9",
    "asset": {"listing_id": "listing_31", "title": "Walnut desk"},
    "state": "ready_for_pickup"
  }'
```

The service creates each buyer and seller channel before it publishes anything to that channel. The response records both emitted updates. For this input, the buyer and seller channels each receive `order.pickup_ready` carrying the order ID, listing ID, title, and state.

```json
{
  "order_id": "ord_1042",
  "state": "ready_for_pickup",
  "updates": [
    {"audience": "buyer", "channel": "marketplace:user:buyer_9", "event": "order.pickup_ready"},
    {"audience": "seller", "channel": "marketplace:user:seller_7", "event": "order.pickup_ready"}
  ]
}
```

`handed_off` goes through the same path and emits `order.handoff_complete`. So the notification event is just a projection of committed order state, which is the safer shape if this endpoint is being called from an ETL job or an order worker and you care about retries producing the same outcome.

## Give a client access

The frontend requests a short-lived token from this service, scoped only to its own channels:

```bash
curl --request POST http://127.0.0.1:8000/realtime/client-token \
  --header 'Content-Type: application/json' \
  --data '{"client_id":"buyer_9","channels":["marketplace:user:buyer_9"]}'
```

One thing needs to stay stable across pipeline retries: the same order, state, and audience should yield the same idempotency key. The service derives that key before publish, so replaying a committed transition does not create a second logical update. When rate limits are returned, use `Retry-After` if it is present; otherwise fall back to exponential delay.

## Check the decision

```bash
pytest -q
```

The focused test sends order `ord_1042` in `ready_for_pickup` state. It expects exactly two destinations, the `order.pickup_ready` event, the seller asset fields, and deterministic idempotency keys. The request-boundary test also verifies the explicit POST method and envelope decoding.

## Repository map

`models.py` defines the incoming order and seller asset types. `handoff.py` maps committed state into audience-specific events. `infrai_client.py` holds the small REST boundary, including envelope errors and backoff handling. `order_service.py` exposes the two HTTP routes.

MIT licensed. See [LICENSE](LICENSE).

## Before this ships: Marketplace Order Notifier

That is the minimal version. Before you run this for real, the details below apply to Marketplace Order Notifier.

**Account & key**

**Marketplace Order Notifier:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK required for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Marketplace Order Notifier: Realtime**
- **Marketplace Order Notifier:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never send your project key to the browser.