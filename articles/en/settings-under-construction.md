# Show a temporary launch page

Open **Settings → Under Construction** to prepare a temporary homepage for a launch or maintenance notice. You can preview it before making it the homepage, use the built-in design or upload a complete HTML document.

## Set the message and preview it

1. Enter a **Page title** and **Message**, or leave a field blank to use its default.
2. Choose **Save homepage and text settings**.
3. Select **View saved page** to open the preview at `/under-construction`.
4. When you are ready to replace the homepage, turn on **Show this page on the homepage** and save again. Verify the public homepage from an unauthenticated browser.

The launch page uses a noindex directive. The homepage switch applies to the home route. Use the website's access controls when you need to restrict access to other public routes.

## Use a custom HTML design

Select **Upload HTML file** and choose one UTF-8 HTML document up to 1 MiB. Embed styles and images or reference hosted assets. The upload replaces the design shown in the preview as soon as it succeeds, and it also changes what visitors see if the homepage switch is on. The saved title and message remain available for the built-in design. Custom designs run in an isolated browser context and cannot submit forms or make background network requests.

Choose **Replace HTML file** to upload another design or **Remove HTML file** to restore the built-in design while retaining those settings. Open the saved preview after either action.

## Restore the published homepage

Clear **Show this page on the homepage**, select **Save homepage and text settings**, and load the public homepage again. When Cloudflare cache clearing is pending, the panel asks you to save the homepage settings again to retry. The regular homepage comes from your [published output](site-publishing.md).
