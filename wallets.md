# RGB Protocol Wallets

The RGB protocol is an exciting development for Bitcoin, enabling smart contracts and digital assets on top of Bitcoin and the Lightning Network. As it's still evolving, the landscape of compatible wallets is also growing.

Here's a list of known RGB protocol wallets, with a focus on those actively developed or mentioned in the community as of mid-2025. Please note that the RGB ecosystem is under continuous development, and wallet compatibility with the very latest protocol versions (e.g., v0.11) might vary. Always check the official repositories or announcements for the most up-to-date information.

| Wallet Name | Platforms | Description | GitHub Repository/Project (if applicable) |
| :---------- | :-------- | :---------- | :---------------------------------------- |
| **MyCitadel Wallet** | Desktop (Linux, macOS, Windows), Web, iOS/iPad, Android | One of the earliest GUI wallets supporting RGB, developed by contributors to the RGB protocol. It offers cross-platform support and can handle fungible RGB assets. | While MyCitadel is a product, the underlying libraries and tools it leverages are often open-source. For example, it integrates with a "MyCitadel Node" which provides RGB smart contract functionality. You might find related code within the broader [RGB-Tools](https://github.com/RGB-Tools) or [LNP-BP](https://github.com/LNP-BP) organizations. |
| **Bitmask Wallet** | Chrome Extension, Web Wallet | The first NFT wallet for RGB, designed to run in a web browser and interact with RGB contracts, similar to MetaMask for Ethereum. It is developed by DIBA, an issuer of unique digital assets on Bitcoin. | Look for repositories related to DIBA or Bitmask within the RGB ecosystem. While a direct "Bitmask Wallet" GitHub repo for the end-product might not be prominent, its components are built on RGB libraries. |
| **Shiro Wallet** | Desktop (Linux) | A wallet server for the RGB protocol. | [fedsten/rgb-resources](https://github.com/fedsten/rgb-resources) often links to it (though the project itself might be under a different organization). |
| **Bitlight Wallet** | Not explicitly stated but aims for modern non-custodial Bitcoin wallet experience. | A modern non-custodial Bitcoin wallet supporting the RGB protocol, with a focus on Bitcoin DeFi and tokenized fiat payment infrastructure. Developed by Bitlight Labs. | Look for "Bitlight Labs" or "Bitlight Wallet" on GitHub. |
| **Iris Wallet** | Android | The first Android wallet for RGB, developed by the team at Bitfinex working on RGB integration. It supports both fungible and non-fungible assets. | While the end-user app might not be directly open-source on GitHub, the underlying RGB libraries and contributions from Bitfinex to the RGB ecosystem are often publicly available. |

---

## Command-Line Tools & Libraries for Developers

While not end-user wallets, these are crucial for wallet development and for power users.

| Tool/Library Name | Description | GitHub Repository |
| :---------------- | :---------- | :---------------- |
| **RGB-Tools/rgb-wallet** | This repository contains the runtime and command-line tool for working with RGB assets. It's a foundational tool for developers and advanced users to interact directly with the protocol. | [https://github.com/RGB-Tools/rgb-wallet](https://github.com/RGB-Tools/rgb-wallet) |
| **RGB-Tools/rgb-lib** | A Rust library that provides tools to build cross-platform RGB compatible wallets. It abstracts away many Bitcoin and RGB internals, simplifying development. | [https://github.com/RGB-Tools/rgb-lib](https://github.com/RGB-Tools/rgb-lib) |
| **RGB-WG/rgb-core** | The consensus-critical code library for RGB smart contracts, handling validation and consensus rules. Essential for any RGB implementation. | [https://github.com/RGB-WG/rgb-core](https://github.com/RGB-WG/rgb-core) |
| **LNP-BP Standards Association Repositories** | The LNP/BP Standards Association leads the development of the RGB protocol. Their GitHub organization contains numerous foundational libraries, standards, and tools that wallets utilize. | [https://github.com/LNP-BP](https://github.com/LNP-BP) |

---

## Important Considerations

* **Protocol Version Compatibility:** As the RGB protocol is actively developing, wallet compatibility with the latest versions (e.g., v0.11) is a key factor. Always verify which RGB protocol version a wallet supports.
* **Client-Side Validation:** RGB heavily relies on client-side validation. This means the wallet software is responsible for validating the history of the assets. This is a powerful feature for privacy and scalability but also means users need reliable software.
* **Lightning Network Integration:** Many RGB use cases leverage the Lightning Network for faster and cheaper transactions. Wallets that seamlessly integrate both Bitcoin on-chain and Lightning Network capabilities are crucial for a full RGB experience.
* **Non-Custodial Nature:** Most RGB wallets aim to be non-custodial, meaning you control your private keys and thus your assets.
* **Early Stages:** The RGB ecosystem is still relatively young compared to other blockchain protocols. Expect ongoing development, new features, and potential changes.

This list provides a starting point for exploring RGB protocol wallets. For the most current information and to contribute to the ecosystem, regularly check the official RGB project websites and the GitHub repositories of the LNP/BP Standards Association and related development teams.