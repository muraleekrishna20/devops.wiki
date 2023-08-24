**`**Moving Jarvic to K8s server**`**

 "jarvic_k8s_cluster": {
            "apps": [
                "jarvic"
            ],
            "environments": {
                "dev": {
                    "active": {
                        "servers": [
                            {
                                "host": "hz-preview-apps-k8s-m01.nferxops.net",
                                "port": "30305"
                            }
                        ]
                    }
                }
            }
        },