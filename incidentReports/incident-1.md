# Incident: 2026-12-03 20-04-00

## Summary

Between 20:04 and 20:34 UTC on 2026-12-03, every pizza order sent to the JWT Pizza service failed. The pizza factory returned `500 "chaos monkey"`, and the JWT Pizza service passed this back to diners as `500 "Failed to fulfill order at factory"`. The event was triggered by a chaos monkey that was deliberately injected into the third-party pizza factory service at 20:04 UTC. The injection was a test of the DevOps team's response time and of whether its alerts worked. No changes were made on our side.

The event was detected by the Grafana **Factory Error** alert rule, which emailed the on-call engineer at 20:08 UTC. The engineer began diagnosing at 20:25 UTC, found the cause in the service logs, and ended the chaos at 20:34 UTC by following the termination link the factory included in its error responses. This **SEV1** incident affected **100%** of users for about 30 minutes. Only internally generated test traffic was running at the time. No real customers were affected, and no support tickets or complaints were submitted.

## Detection

This incident was detected when the Grafana **Factory Error** alert rule fired at 20:08 UTC and emailed Porter Nichols. The rule uses a log query and fires when it counts 7 pizza creation failures within a 5-minute window. It fired 4 minutes after the incident began.

The alert email was not seen until 20:25 UTC, 17 minutes after it was sent. More than half of the incident's 30-minute duration passed before anyone responded.

**Improvement:** Porter Nichols will add a more immediate notification channel for this alert (SMS, a push notification, or a phone call) alongside email. An alert would then reach the responder within minutes, not 17. Removing that delay would have cut the time to mitigation roughly in half.

## Impact

For about 30 minutes, from 20:04 UTC to 20:34 UTC on 12/03/26, every attempt to order a pizza failed, and users received `500 "Failed to fulfill order at factory"`.

This incident affected 100% of the users placing orders. The only traffic during the incident came from the internal traffic generator: a simulated diner ordering a single pizza every ~50 seconds and a larger 22-pizza order every ~5 minutes. No real customers were affected. Other endpoints (menu, login, logout) kept working normally.

No support tickets or social media posts were submitted.

A side effect found in the logs: failed orders were still written to the database (`dinerOrder` and `orderItem` rows) even though the factory never fulfilled them.

## Timeline

All times are UTC.

- _20:04_: Chaos monkey is injected into the third-party pizza factory service. Pizza orders begin to fail.
- _20:08_: Grafana's Factory Error alert fires, and Porter Nichols is notified by email.
- _20:19–20:32_: Service logs show every order request failing with `500 "chaos monkey"` from the factory. In the 20:18–20:32 log export, 18 of 18 orders failed, including the 1-pizza orders that never fail under normal traffic.
- _20:25_: Porter Nichols sees the alert email and starts diagnosing. He checks the metrics to confirm the correct alert fired, then uses the logs to identify what happened and why.
- _20:34_: Porter Nichols follows the `followLinkToEndChaos` link from the factory's error responses in the logs. The response is "Chaos Terminated". Order failures stop within seconds.
- _20:38_: The Grafana alert-resolved email is received. The incident is over.

## Response

After the alert email was sent at 20:08 UTC, Porter Nichols saw it and came online at 20:25 UTC. He used Grafana metrics to confirm that the Factory Error alert was valid. He then searched the service logs, where he found the `"chaos monkey"` failures from the pizza factory and the support link it provided to end the chaos.

The main obstacle to responding was the notification channel. Because the alert went out only by email, it sat unseen for 17 minutes. No escalation was needed, since one engineer diagnosed and resolved the incident.

## Root cause

A chaos monkey was injected into the third-party pizza factory service to test the DevOps team's response time and to confirm that its alerts were working. While it was active, the factory rejected every order. The JWT Pizza service has no alternative way to fulfill orders, so it depends completely on that one external factory, and every order failed. No change on the JWT Pizza side caused the incident.

## Resolution

Service was restored by following the termination link (`followLinkToEndChaos`) that the pizza factory included in every failed order response in the logs. The link returned "Chaos Terminated", and order failures stopped within seconds. Grafana's alert-resolved email at 20:38 UTC confirmed that failures had returned to normal levels, and the incident was declared over.

**How to cut time to mitigation in half:** most of the time to mitigation came before the response started (17 of the 30 minutes). An immediate notification channel would remove most of that delay. A runbook for factory failures would shorten diagnosis: confirm the alert, search the logs for factory error responses and the report link, and follow it.

## Prevention

This is the only incident so far caused by a failure in the third-party pizza factory. To keep this class of incident from recurring, the team should reduce its dependence on a single external factory. One option is an in-house pizza factory. Another is to work with the pizza factory provider on redundant connection methods, so that orders can still be fulfilled if one path fails.

## Action items

All action items are owned by **Porter Nichols**.

1. **Faster alert notification:** add an immediate channel (SMS, a push notification, or a phone call) to the Factory Error alert alongside email, so alerts are seen within minutes.
2. **Stop saving failed orders as if they succeeded:** when the factory rejects an order, roll back the `dinerOrder` and `orderItem` inserts or mark the order as failed. The database should not hold orders that were never fulfilled.
3. **Reduce dependence on the pizza factory:** evaluate building an in-house pizza factory, or arrange redundant connection methods with the factory provider so orders can still be fulfilled if one fails.
4. **Factory failure runbook:** document the response steps (confirm the alert in metrics, search the logs for factory error responses and the report link, follow the link to end the chaos) so any responder can resolve similar incidents quickly.
