# Markdown everywhere!

This Micro.blog plug-in publishes a Markdown copy of every published blog post. A post at `/2026/11/28/hello-world.html` gets a copy at `/2026/11/28/hello-world.md`. A post with a directory-style URL gets an `index.md` inside that directory.

The blog’s `/index.md` contains the 25 most recent posts, newest first, with links to their individual Markdown files. The files use the post body supplied to Hugo, preserving Markdown formatting, other inline HTML, and shortcode syntax.

HTML `<img>` tags with a usable `src` become Markdown images, including images inside plain HTML paragraphs that contain only images. The export carries over alt text and titles, and resolves relative image URLs against the original post so the images also work on `/index.md`. Image dimensions and styling are left to the reader.

After deleting a post or uninstalling the plug-in, use **Rebuild** in your Micro.blog logs to remove obsolete Markdown files from your blog.

<img src="https://raw.githubusercontent.com/microdotblog/plugin-markdown/main/markdown-everywhere.png" width="150" height="150" alt="Markdown everywhere! icon">
