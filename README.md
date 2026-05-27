# amadeus-booking-search-17tra

## Overview

This n8n workflow provides a unified API endpoint to search for flights or hotels using the Amadeus Travel APIs. It handles input validation, OAuth2 token acquisition, dynamic routing based on the request type ('flight' or 'hotel'), and formats the search results into a clean JSON output. It integrates with Amadeus's test environment for demonstration or development purposes.

## Features

- Unified webhook endpoint for flight and hotel searches.
- Dynamic routing of requests based on 'type' parameter.
- Amadeus OAuth2 token management.
- Input validation for required parameters.
- Formatted flight and hotel search results.
- Basic error handling for API responses and invalid requests.
- Integration with Amadeus Flight Offers Search (v2) and Hotel Offers Search (v3) APIs.

## Services Used

- Amadeus Developer APIs (OAuth2, Flight Offers Search, Hotel Offers Search)

## Trigger

The workflow is triggered by an incoming HTTP POST request to its webhook URL.

## Prerequisites

- An active n8n instance.
- An Amadeus Developer Account with API Key (Client ID) and Secret (Client Secret) for the 'Self-Service' APIs (specifically 'Flight Offers Search' and 'Hotel Search').

## Credentials

- Amadeus Client ID
- Amadeus Client Secret

## Configuration

1. Import the provided n8n workflow JSON into your n8n instance.
2. In the 'Get OAuth Token' node, replace 'aNYXeNAvrCIal2odcG2aKexG3V2TAm0w' with your Amadeus Client ID.
3. In the 'Get OAuth Token' node, replace 'yMhKcfPDHA5CQ54V' with your Amadeus Client Secret.
4. Activate the workflow to make the webhook endpoint live.

## Usage

1. Once activated, send a POST request to your n8n webhook URL (e.g., https://your-n8n-url/webhook/amadeus-search).
2. For Flight Search: Include 'type': 'flight', 'origin' (IATA code), 'destination' (IATA code), 'departureDate' (YYYY-MM-DD), and optionally 'adults' in the request body.
3. Example Flight Request Body: {"type":"flight","origin":"MAD","destination":"NYC","departureDate":"2024-08-01","adults":1}
4. For Hotel Search: Include 'type': 'hotel', 'cityCode' (IATA city code), 'checkInDate' (YYYY-MM-DD), 'checkOutDate' (YYYY-MM-DD), and optionally 'adults' in the request body.
5. Example Hotel Request Body: {"type":"hotel","cityCode":"PAR","checkInDate":"2024-09-01","checkOutDate":"2024-09-05","adults":2}
6. Review the JSON response containing formatted flight or hotel search results, or an error message if the request was invalid or an issue occurred.

## Troubleshooting

- 400 Bad Request / 'Invalid request. Please provide 'type'': Ensure your POST request body includes 'type' (flight or hotel) and other required parameters.
- 500 Internal Server Error / 'Authentication failed. Please check API credentials.': Verify your Amadeus Client ID and Client Secret in the 'Get OAuth Token' node. Ensure your Amadeus account is active.
- No flights/hotels found: Check the search parameters (origin, destination, dates, cityCode) for correctness and availability in Amadeus's test data.
- Workflow fails at 'Get OAuth Token': Check network connectivity from n8n to Amadeus API. Confirm Amadeus credentials are valid and the API endpoint is correct.
- Output data structure incorrect: The Code nodes ('Format Flight Results', 'Format Hotel Results') are designed for specific Amadeus API responses; changes in Amadeus API structure might require adjustments to these nodes.

## Security Notes

- The Amadeus Client ID and Client Secret are hardcoded directly within the 'Get OAuth Token' node. For production environments, these should be stored securely as n8n environment variables (e.g., using `={{ $env.AMADEUS_CLIENT_ID }}` and `={{ $env.AMADEUS_CLIENT_SECRET }}`) to prevent exposure and facilitate management.
- This workflow uses the Amadeus Test API environment (test.api.amadeus.com). For production use, the API URLs in the HTTP Request nodes would need to be updated to the production Amadeus API endpoints.
- No rate limiting or extensive input sanitization beyond basic validation is implemented. Consider adding these for public-facing deployments.
