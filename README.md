# E-commerce Storefront UI Demo

![Stack](https://img.shields.io/badge/Stack-HTML%20%2F%20CSS-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Storefront%20demo-0f3cb0?style=flat-square)

[Prerequisites](#prerequisites) · [Walkthrough](#step-by-step-walkthrough) · [File flow](#how-the-files-fit-together) · [Troubleshooting](#troubleshooting)

---

A static storefront layout inspired by marketplace interfaces. This is a frontend exercise, not an official Daraz product or a checkout service.

Open `index.html` in a browser to preview the layout. Keep the `css/` and `image/` folders beside it so relative paths resolve.

## Prerequisites

A modern browser; no server or package setup is required for a static preview.

## Step-by-step walkthrough

1. Clone or download the repository.
2. Leave `css/` and `image/` next to `index.html`.
3. Open `index.html` and review the header, catalog presentation, and image sizing.
4. Resize the viewport to check wrapping and overflow. After editing markup, recheck all relative image and stylesheet links.

## How the files fit together

| Path | Role |
| --- | --- |
| [`index.html`](index.html) | Storefront markup |
| [`css/`](css/) | Stylesheets |
| [`image/`](image/) | Local image assets |

The storefront structure is in `index.html`; style changes go in `css/`, and bundled visuals live in `image/`.

## Troubleshooting

<details>
<summary>Common preview and setup issues</summary>

Missing styles or images usually mean a folder path changed. Verify the relative paths before adjusting markup.

</details>

## Scope and limitations

> [!NOTE]
> A visual exercise only. It is not a marketplace, official brand integration, or checkout.
