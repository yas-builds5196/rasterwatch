# Security

**Please do not post security problems as a public issue.** Open the **Security** tab of this page and choose **Report a vulnerability**. Only the maintainer sees it.

Tell us what you found, how to repeat it, and your versions of Rasterwatch and Windows. We try to answer within 7 days. Fixes go into the newest version only.

## What Rasterwatch does and does not do

- It has no kernel driver and changes nothing on the graphics card.
- It runs without administrator rights. Only measuring frame rates needs them: you start that yourself, and Windows asks first. It then runs Intel's PresentMon, and only if the file is exactly the expected one.
- It has no telemetry and no automatic updates. The AI models page talks to AI programs on your own PC only.
