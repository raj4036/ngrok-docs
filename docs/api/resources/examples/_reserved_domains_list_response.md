<!-- Code generated for API Clients. DO NOT EDIT. -->

#### Example Response

```json
{
  "next_page_uri": null,
  "reserved_domains": [
    {
      "acme_challenge_cname_target": null,
      "certificate": null,
      "certificate_management_policy": {
        "authority": "letsencrypt",
        "private_key_type": "ecdsa"
      },
      "certificate_management_status": {
        "provisioning_job": {
          "error_code": null,
          "msg": "Managed certificate provisioning in progress.",
          "retries_at": null,
          "started_at": "2025-07-29T10:05:42Z"
        },
        "renews_at": null
      },
      "cname_target": "4knqktdwka2umyjjc.afzngn7rsuu2xu3d.local-ngrok-cname.com",
      "created_at": "2025-07-29T10:05:42Z",
      "description": "Device 0001 Dashboard",
      "domain": "manage-0002.app.example.com",
      "error_redirect_url": null,
      "http_endpoint_configuration": null,
      "https_endpoint_configuration": null,
      "id": "rd_30Xozm40ssKVhYg6FQ8w017X859",
      "is_dev": false,
      "metadata": "{\"service\": \"dashboard\"}",
      "region": "",
      "uri": "https://api.ngrok.com/reserved_domains/rd_30Xozm40ssKVhYg6FQ8w017X859"
    },
    {
      "acme_challenge_cname_target": null,
      "certificate": {
        "id": "cert_30XozcqmrJatdMzsEeQPBJ8XeWO",
        "uri": "https://api.ngrok.com/tls_certificates/cert_30XozcqmrJatdMzsEeQPBJ8XeWO"
      },
      "certificate_management_policy": null,
      "certificate_management_status": null,
      "cname_target": "2udamkamcl8pjmrff.afzngn7rsuu2xu3d.local-ngrok-cname.com",
      "created_at": "2025-07-29T10:05:41Z",
      "domain": "myapp.mydomain.com",
      "error_redirect_url": null,
      "http_endpoint_configuration": null,
      "https_endpoint_configuration": null,
      "id": "rd_30XozkdqTelSE37j2ww95vGAWMe",
      "is_dev": false,
      "region": "",
      "uri": "https://api.ngrok.com/reserved_domains/rd_30XozkdqTelSE37j2ww95vGAWMe"
    },
    {
      "acme_challenge_cname_target": null,
      "certificate": null,
      "certificate_management_policy": null,
      "certificate_management_status": null,
      "cname_target": null,
      "created_at": "2025-07-29T10:05:11Z",
      "description": "Your dev domain",
      "domain": "harmless-kit-fast.ngrok-free.dev",
      "error_redirect_url": null,
      "http_endpoint_configuration": null,
      "https_endpoint_configuration": null,
      "id": "rd_30XovscyF1lkIHZSCyiIU26SFUv",
      "is_dev": true,
      "region": "",
      "uri": "https://api.ngrok.com/reserved_domains/rd_30XovscyF1lkIHZSCyiIU26SFUv"
    }
  ],
  "uri": "https://api.ngrok.com/reserved_domains"
}
```
