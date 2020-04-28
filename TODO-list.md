This is the current master TODO list for QPixel. If you're looking for something to do, pick something from this list that **doesn't** already have an issue number (i.e. is not already in progress), create an issue for it, and make your changes as per CONTRIBUTING.md.

You can find more information about some of these tasks in the [use cases and wireframes](https://github.com/codidact/feature-development/projects/1) (in particular, the "wireframe review" column).

Code tasks:

 * [x] Migrate posts to using categories, inc. a new Category model (see schema). Only allow specific post types in each category (see schema; Category_PostType) **Taken &mdash; see [#29](https://github.com/codidact/qpixel/pulls/29)**.
 * [ ] Add support for per-category and per-post licensing, from a subset of reasonable licenses.
 * [ ] Add support for more post types (like an Article/Blog post type that allows comments but no answers).
 * [ ] Figure out a repeatable process for data import for new communities.
 * [ ] Update error template to match the rest of the site, and set up 500 error logging to database.
 * [ ] Add Markdown editor controls to post fields
 * [ ] Add support for an (optional) "professional-services disclaimer", to be displayed at the top of the right column, like is used on SE sites like Law, Medicine, and Mi Yodeya.
 * [ ] Add tag lists per-tag-set and link them in the category header (Tags links to tag list for the category's tag set)
 * [ ] Add some SEO, somehow
 * [ ] Remove reputation (and its calculations) and add a TrustLevel reference to users
 * [ ] Add async job to recalculate user's trust level and trigger it on events that potentially impact it
 * [ ] Move posts to counting upvotes, downvotes, net votes, and "score". Display upvotes and downvotes; sort by score. Score calculation:  
       ![](https://user-images.githubusercontent.com/10406565/78502558-9f804600-7759-11ea-966a-c9c0a37a4172.png)
 * [ ] Change comments to have a parent comment and display comments as threads.
 * [ ] Allow voting (up/down) on comments (maybe).
 * [ ] Add support for migrating posts between categories.
 * [ ] Add a moderator tool to disassociate posts from user accounts

Doc tasks (a mix of standalone documents, like help topics, and bits of UI and other messaging):

Main user documentation project tracker is at <https://github.com/codidact/docs/projects/3>

 * [ ] Write a help topic (i.e. user-facing) that explains the system of trust levels.
 * [ ] Write a help topic that explains answer scoring in user-facing terms.  It's ok to explain the formula later, but the key point is that answer ranking tries to prioritize the answers that have the strongest consensus (least controversy).
 * [ ] Develop wording for a small set of general close (hold) reasons, including the text close-voters see, the text that is displayed on the question, and the guidance we give the author about how to address it.  See the "hold" use cases for starting points.
 * [ ] Develop wording for a small set of post flags, names and short explanations.  (See use cases for starting points.)
 * [ ] Develop wording for a small set of comment flags, names and short explanations.  (See use cases for starting points.)
