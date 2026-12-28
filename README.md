# POPJAM Pixel for Google Tag Manager

A tag template that adds the [POPJAM](https://popjam.io) Pixel to your site. The pixel counts the visits your POPJAM
ads bring and records a share of them, so you can see which ad brought each visitor and what they did.

## Set it up

1. In Google Tag Manager, open your website's container and add a new tag. Under **Tag Configuration**, open the
   Community Template Gallery and choose **POPJAM Pixel**.
2. Paste your **site key**. You find it in POPJAM under **Visitors**. It starts with `pjs_`.
3. Under **Triggering**, choose **All Pages**. Save the tag, then press **Submit** and **Publish**.

POPJAM shows the site as live after the first visit.

If you already added the pixel as a Custom HTML tag, remove that tag when you publish this one. A page that has both
loads the pixel once.

## Consent

**Wait for analytics consent** is on by default. When your site uses Google Consent Mode, the tag loads the pixel only
once `analytics_storage` is granted. Without Consent Mode the tag loads it at once, and the pixel applies its own rule:
where consent is required, it stores and sends nothing until your cookie banner says yes.

## What the tag may do

| Permission                                      | Why               |
| ----------------------------------------------- | ----------------- |
| Inject scripts from `https://popjam.io/px/p.js` | Loads the pixel   |
| Read the `analytics_storage` consent state      | Waits for consent |

It sets no cookies, reads no data layer and touches no global variables. If your site has a content security policy,
allow scripts from `https://popjam.io` and connections to `https://api.popjam.io`.

What the pixel collects, and what it never records: <https://popjam.io/privacy>.

## Help

Open an issue in this repository, or write to info@popjam.io. Please never post visitor data in an issue.

## License

Apache 2.0, see [LICENSE](LICENSE).
