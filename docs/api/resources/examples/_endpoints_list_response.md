<!-- Code generated for API Clients. DO NOT EDIT. -->

#### Example Response

```json
{
  "endpoints": [
    {
      "bindings": [
        "public"
      ],
      "created_at": "2025-07-29T10:06:02Z",
      "description": "sample cloud endpoint",
      "domain": {
        "id": "rd_30Xp1aJxSDA3D1uguRlp4oTPogT",
        "uri": "https://api.ngrok.com/reserved_domains/rd_30Xp1aJxSDA3D1uguRlp4oTPogT"
      },
      "hostport": "endpoint-example2.com:443",
      "id": "ep_30Xp2MwNii42Ebtm0CdA9sUxLxq",
      "metadata": "{\"environment\": \"staging\"}",
      "pooling_enabled": false,
      "proto": "https",
      "public_url": "https://endpoint-example2.com",
      "traffic_policy": "{\"on_http_request\":[{\"actions\":[{\"type\":\"deny\",\"config\":{\"status_code\":404}}]}]}",
      "type": "cloud",
      "updated_at": "2025-07-29T10:06:02Z",
      "uri": "https://api.ngrok.com/endpoints/ep_30Xp2MwNii42Ebtm0CdA9sUxLxq",
      "url": "https://endpoint-example2.com"
    },
    {
      "bindings": [
        "public"
      ],
      "created_at": "2025-07-29T10:06:00Z",
      "hostport": "886e67e03d40.ngrok.paid:443",
      "id": "ep_30Xp1yVvvNe46QR8oB18ECyrkrF",
      "name": "command_line",
      "pooling_enabled": false,
      "principal": {
        "id": "usr_30XovRnPLv1hmcb60cV0ruTOhbw",
        "uri": ""
      },
      "proto": "https",
      "public_url": "https://886e67e03d40.ngrok.paid",
      "tunnel": {
        "id": "tn_30Xp1yVvvNe46QR8oB18ECyrkrF",
        "uri": "https://api.ngrok.com/tunnels/tn_30Xp1yVvvNe46QR8oB18ECyrkrF"
      },
      "tunnel_session": {
        "id": "ts_30Xp1zp8XOr0xzE4rfq38kEgEIz",
        "uri": "https://api.ngrok.com/tunnel_sessions/ts_30Xp1zp8XOr0xzE4rfq38kEgEIz"
      },
      "type": "ephemeral",
      "updated_at": "2025-07-29T10:06:00Z",
      "upstream_url": "http://localhost:80",
      "url": "https://886e67e03d40.ngrok.paid"
    },
    {
      "bindings": [
        "public"
      ],
      "created_at": "2025-07-29T10:05:58Z",
      "domain": {
        "id": "rd_30Xp1aJxSDA3D1uguRlp4oTPogT",
        "uri": "https://api.ngrok.com/reserved_domains/rd_30Xp1aJxSDA3D1uguRlp4oTPogT"
      },
      "edge": {
        "id": "edgtls_30Xp1eCUQNhDqQi4Y3YLq9Qt1VG",
        "uri": "https://api.ngrok.com/edges/tls/edgtls_30Xp1eCUQNhDqQi4Y3YLq9Qt1VG"
      },
      "hostport": "endpoint-example2.com:443",
      "id": "ep_30Xp1YUn8CDngUNpTk6ADsVET1I",
      "pooling_enabled": false,
      "proto": "tls",
      "public_url": "tls://endpoint-example2.com",
      "type": "edge",
      "updated_at": "2025-07-29T10:05:58Z"
    }
  ],
  "next_page_uri": null,
  "uri": "https://api.ngrok.com/endpoints"
}
```
