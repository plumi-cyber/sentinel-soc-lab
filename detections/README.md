# Detections

## NRT Authentication Methods Changed for VIP Users

- Source: Microsoft template, Microsoft Entra ID solution (Content hub), template version 1.0.7. Microsoft's Sentinel content: [Azure/Azure-Sentinel](https://github.com/Azure/Azure-Sentinel).
- I used the query unchanged. My settings and test results are in [docs/04-vip-detection.md](../docs/04-vip-detection.md).
- Depends on a watchlist with alias `VIPUsers` and a column `User Principal Name`. See [VIPUsers.sample.csv](VIPUsers.sample.csv).

To do: export the rule from my workspace and add the JSON here.
