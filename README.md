# NSFW Content Creator Blocklists

![Warning](https://img.shields.io/badge/Warning-18%2B%20Adults%20Only-red)
![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-yellow.svg)

---

> ⚠️ **WARNING: ADULTS ONLY (18+)**
>
> This repository contains references to content of a sexually explicit, graphic, and potentially disturbing nature. The content is intended strictly for adults. If you are not of legal age in your jurisdiction or if you are offended by such material, please leave this page immediately.

## 🧐 About This Repository

This repository provides curated, plain-text blocklists of 18+ content creators. These lists are intended for **filtering and blocking purposes only**. They are designed to be used with browser extensions, scripts, or other tools to help users control their online experience and avoid specific types of content they do not wish to see.

**This repository does not contain any direct links, images, videos, or illegal content.** The data is provided in a simple, non-executable format.

## 📝 Format

Each entry in the blocklists follows a strict `[service];[id]` format.

**Example:**
```
patreon;1234567890
fanbox;0987654321
```

-   `[service]`: The name of the platform or service (e.g., onlyfans, patreon, etc.).
-   `[id]`: The unique identifier or username of the creator on that platform.

## 🗂️ Categories

The blocklists are organized by category into separate `.txt` files.

> **CONTENT WARNING:** The categories listed below are explicit and may be disturbing to many users. Proceed with caution.

-   `ai_themed.txt`: Creators focused on AI-generated or AI-themed explicit content.
-   `scat.txt`: Creators involved with coprophilia-related content. **(WARNING: Extremely graphic and unconventional content)**.
-   `guro.txt`: Creators involved with "guro" or erotic gore/violence. **(WARNING: Extremely graphic, violent, and disturbing content)**.

## 🛠️ How to Use

These lists are intended to be used programmatically. You can parse these text files with your own scripts or integrate them with browser extensions that support custom filter lists (e.g., uBlock Origin, AdGuard, etc.) to block profiles or content associated with the listed IDs.

This repository does not provide tools or instructions on how to use these lists. Users are expected to have the technical knowledge to implement them for their own filtering needs.

## ⚖️ Important Disclaimers

Please read the following carefully before using any data from this repository.

*   **For Filtering & Blocking Purposes Only**: The lists provided here are created and shared with the sole intention of being used as a tool for content filtering and blocking. They are meant to help users avoid content they find undesirable, not to find it.
*   **No Prohibited Content is Hosted**: This repository contains **only plain text files** with identifiers. It does not host, link to, distribute, or provide access to any of the actual explicit or illegal media. All content is in compliance with GitHub's Terms of Service regarding repository contents.
*   **No Endorsement or Promotion**: The inclusion of any creator ID in these lists does not constitute an endorsement, promotion, or advertisement of their content. The purpose is the exact opposite.
*   **User Responsibility**: You are solely responsible for how you use the information in this repository. You must comply with all applicable local, national, and international laws, as well as the terms of service of any platform you use these lists on. The maintainers of this repository are not liable for any misuse of this data.
*   **Accuracy Not Guaranteed**: The lists are maintained on a best-effort basis and may contain errors, be incomplete, or become outdated. They are provided "as-is" without any warranty.

## 🤝 Contributing

Pull requests are welcome. If you wish to contribute, please ensure your submissions adhere to the `[service];[id]` format and are relevant to the existing categories. Do not add direct links or any content other than the text identifiers.

## 📜 License

This project is licensed under the [Apache-2.0](LICENSE).
