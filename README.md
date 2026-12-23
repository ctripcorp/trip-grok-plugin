# Trip.com Flight Search for Grok

Search and compare flights in Grok with [Trip.com](https://www.trip.com/). Ask for specific travel dates or a flexible window, and Grok can look up fares that fit your schedule and budget.

## Example prompts

Exact dates

> Find nonstop flights from San Francisco to Tokyo departing March 14, 2027 and returning March 24, 2027 for two adults.

Flexible dates

> I want to fly from New York to London sometime between April 5, 2027 and April 19, 2027 for about a week. Which dates have the lowest fares?

## How it works

The plugin connects to Trip.com's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server. The server configuration is in [mcp.json](mcp.json) and points to `https://fly.trip.com/flight/mcp/grokbot`.

Grok uses `search_flights` for fixed dates, `search_low_price_flights_v2` for flexible dates, `search_low_price_flights` as a legacy low-fare search and `flight_tools_intro` for guidance on choosing a tool. The plugin only searches. It does not book, hold or change reservations. To book a flight, visit [Trip.com](https://www.trip.com/).

## Credits

This plugin is adapted from the Trip.com plugin in the [cursor/plugins repository](https://github.com/cursor/plugins/tree/48669ee2546d78385e7ef9373fa389050f03b910/third_party/trip-com).

## License

Released under the [MIT License](LICENSE).
