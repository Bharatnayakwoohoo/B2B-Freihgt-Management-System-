# Freight-Matching Platform – live working model

Interactive simulation of the SRS v1.0 rules (Live Unloading only). Prototype logic runs in your browser; no real payments or APIs.

## 1 · Load & trip lifecycle (FR-2, FR-3, FR-4)

Post a load, match it using equipment tags and compliance status, pre-authorize funds, then walk the trip through each stage.

Load type

Required equipment tag (FR-2.5)

Base freight (₹)

Holding Pen expiry (sec, demo)

**Holding Pen:**

## Carriers (live eligibility)

## Double-entry ledger (FR-4.2)

Provider references are not used here; the internal ledger is the source of truth. Repeated commands are ignored by idempotency key (FR-4.6).

## 2 · Geofence arrival & hysteresis (FR-5.1, 5.2)

100 m destination circle. Arrival is confirmed only after 3 consecutive inside pings within a 3-minute window. GPS noise resets the streak.

Not arrived

## 3 · Detention calculator (FR-5.3 – 5.7)

Free time is 3 h of *counted* time. Counting pauses outside operating hours, on weekends and on holidays. Warning at 2 h 45 min. Rate range ₹1–₹2/min.

Arrival confirmed at

Delivery OTP recorded at

Shipper opens

Shipper closes

Rate ₹/min (1–2)

Holiday date (optional)

Weekends paused

## 4 · Pre-flight check (FR-6.1 – 6.3)

Hours before pickup

Distance moved toward pickup (km)

Minimum movement threshold (km, configurable)

## 5 · GPS anomaly & SOS (FR-6.4 – 6.7)

Deviation from mapped route (km)

GPS accuracy (m)

Stationary on highway (min)

Location

## 6 · Compliance Vault (FR-7)

Edit days-to-expiry for each document. T-minus 7 raises a warning; the nightly job suspends expired carriers, who then drop out of matching (FR-7.5). History stays intact.

## 7 · Offline cryptographic OTP (FR-8.4, 8.5, NFR-5.15)

The device derives a token with HMAC-SHA-256 (WebCrypto) from a device-bound key, shipment, stop and a 5-minute window. The server recomputes it, rejects replays and wrong context.

Shipment

Stop

Verify against stop

Clock skew at verify (minutes)

——