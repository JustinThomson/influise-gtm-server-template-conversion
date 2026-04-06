# Influise - Server Conversion

The **Influise Server Conversion Tag** allows you to send conversion events from your GTM Server container to Influise, using either a clickId or a customer identifier for attribution.

This server-side tag complements the web container tags:

- **Web Tag 1:** Capture Click ID from URL and store in cookie.
- **Web Tag 2:** Send conversion from browser using clickId or customer ID.
- **Server Tag:** Send conversions from server-side events (e.g., GA4 or other server events) to Influise directly.

## Features

- Works in GTM Server containers
- Automatically maps incoming event parameters (`customer_id`, `click_id`, `conversion_value`, `payment_id`) to the Influise API
- Optional debug logging
- Skips events if no identity is available

## Setup

1. Add the tag to your GTM Server container.
2. Provide your Influise API Key.
3. Optionally enable debug logging.
4. Trigger the tag on your conversion event(s).

## Template Parameters

| Parameter      | Required | Description |
|----------------|----------|-------------|
| `apiKey`       | Yes      | Your Influise API Key from the dashboard. |
| `debug`        | No       | Enable console logging for debugging purposes. |

## Permissions

This tag requires the following server-side permissions:

- `http_request` – To send HTTP requests to Influise API
- `logging` – To log debug messages
- `event_data` – To access incoming event data

## License

This template is released under the [Apache 2.0 License](LICENSE).
