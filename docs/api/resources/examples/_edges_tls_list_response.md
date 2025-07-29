<!-- Code generated for API Clients. DO NOT EDIT. -->

#### Example Response

```json
{
  "next_page_uri": null,
  "tls_edges": [
    {
      "backend": null,
      "created_at": "2025-07-29T10:06:08Z",
      "description": "acme tls edge",
      "hostports": [
        "example.com:443"
      ],
      "id": "edgtls_30Xp2yEW6Hp7ZeVnftO1jqdFcA3",
      "ip_restriction": null,
      "metadata": "{\"environment\": \"staging\"}",
      "mutual_tls": null,
      "policy": null,
      "tls_termination": null,
      "traffic_policy": null,
      "uri": "https://api.ngrok.com/edges/tls/edgtls_30Xp2yEW6Hp7ZeVnftO1jqdFcA3"
    },
    {
      "backend": {
        "backend": {
          "id": "bkdhr_30Xp1aI0JQ3hPyAoqcGegVc8z9B",
          "uri": "https://api.ngrok.com/backends/http_response/bkdhr_30Xp1aI0JQ3hPyAoqcGegVc8z9B"
        },
        "enabled": true
      },
      "created_at": "2025-07-29T10:05:57Z",
      "description": "acme tls edge",
      "hostports": [
        "endpoint-example2.com:443"
      ],
      "id": "edgtls_30Xp1eCUQNhDqQi4Y3YLq9Qt1VG",
      "ip_restriction": null,
      "mutual_tls": null,
      "policy": null,
      "tls_termination": null,
      "traffic_policy": null,
      "uri": "https://api.ngrok.com/edges/tls/edgtls_30Xp1eCUQNhDqQi4Y3YLq9Qt1VG"
    }
  ],
  "uri": "https://api.ngrok.com/edges/tls"
}
```
