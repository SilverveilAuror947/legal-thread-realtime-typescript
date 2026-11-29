# A legal thread that shows its next obligation

I built this small TypeScript service for a solo SaaS migration from an in-house realtime stack. The useful unit is one matter thread. Intake creates the channel, signed document delivery becomes an event, and the deadline follow-up is published in the same order every time.

Infrai keeps that migration to one credential and one consistent realtime interface. The service uses plain HTTP, reads `INFRAI_API_KEY`, and gives a browser a scoped realtime token instead of exposing the server key. The code is the main explanation.

## The working path

`src/legal_thread.ts` validates the intake boundary with zod. It then publishes three domain events to `matter-{matterId}`. `src/infrai_client.ts` decodes `{ok, data, error, metadata}` before inspecting status, preserves the API error, honors `Retry-After`, and attaches an idempotency key to each write.

Typing indicators and read receipts belong beside these events in the same thread. A client can subscribe to the channel and use its own UI state for those transient signals; this example keeps the durable matter decisions visible and auditable.

## Migration cutover

1. Run the focused test and typecheck.
2. Set `INFRAI_API_KEY` in the service environment.
3. Create one channel per active matter and issue client tokens with only the channel and capabilities required by that client.
4. Send a test intake, signed delivery, and deadline event; verify the returned envelope is `ok`.
5. Switch the thread writer to this service, then retain the in-house writer as the rollback destination.

Rollback is a configuration change: stop publishing new events from this process, point the thread writer back to the in-house path, and replay the three domain decisions from the matter record. The client contract remains the event names above.

## One decision in a test

The test feeds matter `m-1`, client `c-1`, document `signed.pdf`, and an ISO deadline. Its expected result is channel `matter-m-1` and event order `matter.intake`, `document.signed_delivery`, `deadline.follow_up`.

```sh
npm install
npm test
npm run typecheck
INFRAI_API_KEY=your-key npm start
```

The live command sends the example matter to Infrai. Keep the key in the environment.

## Files

- `src/infrai_client.ts` is the small envelope-aware HTTP client.
- `src/legal_thread.ts` owns the legal matter decision.
- `src/legal_thread.test.ts` checks the observable event order.
- `src/main.ts` is the runnable migration example.

## License

MIT

## Wiring it up for real: Legal Thread Realtime Typescript

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Legal Thread Realtime Typescript.

**Account & key**

**Legal Thread Realtime Typescript:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Legal Thread Realtime Typescript: Realtime**
- **Legal Thread Realtime Typescript:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
