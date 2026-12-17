This repo is just a place to host images (or other files) that need a
permanent, public link — for example, embedding an image somewhere that
can't use an uploaded file directly.

## Uploading a new file

1. Go to the repo's main page on GitHub.
2. Click **Add file → Upload files**.
3. Drag and drop your file in, then scroll down and click **Commit changes**
   (committing directly to `main` is fine).

## Getting a permanent link

Uploading the file is not enough on its own — you also need to **tag a
release**, which locks in a link that will never change, even if someone
else uploads more files later.

1. From the repo's main page, click **Releases** in the right-hand sidebar.
2. Click **Create a new release**.
3. Click **Choose a tag**, type a new tag name (e.g. `v2`, `v3` — just go up
   by one each time), then click **Create new tag: vX on publish**.
4. Leave the target as `main`.
5. Give it any title (the tag name is fine), then click **Publish release**.

## Building the link

Once the release is published, your file's permanent link is:

https://cdn.jsdelivr.net/gh/NinefoldMarketing/public-assets@tag-you-just-chose/filename

For example, if you uploaded `logo.png` and tagged it `v2`:

https://cdn.jsdelivr.net/gh/NinefoldMarketing/public-assets@v2/logo.png

**Important:** always use the tag you just created in the link (`@v2`, not
`@main`). A link using `@main` can break or change later if someone uploads
something else — a link using a specific tag never will.

**Note:** avoid spaces in the file name, so the link is easier to create
