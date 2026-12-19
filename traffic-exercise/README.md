# Which traffic balance?

A two-question sample for Canton 3.x operators and wallet integrators. Download [traffic.html](traffic.html) with GitHub’s **Download raw file** button and open it in a browser. Switch between English and 简体中文 at any point. The exercise uses fixed, invented values. It has no dependencies, network requests, storage or analytics. The reference link opens the official documentation when you choose it.

下载 [traffic.html](traffic.html) 后在浏览器中打开，点击右上角的「简体中文」。练习只使用模拟数据，无需连接钱包或节点。仅点击参考链接时才需要联网。

## Try it here without running code

Alice and Bob submit independently on the same validator. Each submission has one non-admin `actAs` party. Node traffic is sufficient. Both wallets hold 25 CC. The local accounts hold 0 and 3,000 traffic units respectively. Each submission has an estimated cost of 1,200 units at prepare.

1. With accounting and enforcement on, who fails the local check at prepare?
2. With only accounting on, does the same balance still prevent preparation?

<details>
<summary>Explanation / 答案</summary>

Alice falls short by 1,200 units. Bob passes this check. A wallet balance in CC does not automatically fund a local traffic account. With enforcement off, accounting continues without rejecting either submission for this balance. Other checks still apply.

Alice 的本地额度差 1,200 个流量单位。Bob 通过这项检查。钱包里的 CC 不会自动增加本地流量额度。只记账时，两笔提交都不会因为这项余额检查而被拦截，仍须通过其他检查。

</details>

## Reproduce the exercise

- In case 1, A and C should offer another attempt. B should explain the shortfall and unlock case 2.
- Change language after answering. The case and feedback should persist.
- Continue. Only the enforcement flag changes. In case 2, A and B should invite another attempt. C should offer a reset.
- Reset and confirm case 1 appears without a selected answer.

See [Local Traffic Management](https://docs.canton.network/global-synchronizer/production-operations/local-traffic-management) and [Synchronizer Traffic](https://docs.canton.network/global-synchronizer/deployment/synchronizer-traffic). This independent preview covers one decision in two modes. It does not model the full submission path or instruct operators to change a live configuration.

The exercise code is licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0). The accompanying text is available under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).
