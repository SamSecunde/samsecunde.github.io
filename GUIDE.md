# How to edit your site

Edit a file, then commit and push. The site rebuilds from your repo.

| To change | Edit |
|---|---|
| Name, tagline, menu | `_config.yml` |
| Photo | replace `assets/img/profile.png` |
| About text | `about.md` |
| Contact links and icons | `_data/contacts.yml` |
| Home page buttons | `_data/buttons.yml` |
| Resume | `_data/resume.yml` |
| Projects | `_data/projects.yml` |
| Pictures | add to `assets/img/gallery/`, then list in `_data/gallery.yml` |

## New blog post

Create a file in `_posts` named `YYYY-MM-DD-short-title.md`:

    ---
    title: My new post
    category: devlog
    ---

    Write your post here.

For a top picture, put it in `assets/img/posts/` and add this line between the dashes:

    thumbnail: /assets/img/posts/my-picture.jpg

In the `.yml` files, keep the spacing the same as the examples.
If a value contains a colon followed by a space, put the whole value in quotes.
