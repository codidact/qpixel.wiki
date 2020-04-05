This is the current master TODO list for QPixel. If you're looking for something to do, pick something from this list that **doesn't** already have an issue number (i.e. is not already in progress), create an issue for it, and make your changes as per CONTRIBUTING.md.

 * [ ] Migrate models to Codidact schema (multiple people can work on this)
 * [ ] Migrate posts to using categories, inc. a new Category model (see schema). Only allow specific post types in each category (see schema; Category_PostType).
 * [ ] Remove reputation (and its calculations) and add a TrustLevel reference to users
 * [ ] Add async job to recalculate user's trust level and trigger it on events that potentially impact it
 * [ ] Move posts to counting upvotes, downvotes, net votes, and "score". Display upvotes and downvotes; sort by score. Score calculation:  
       ![](https://user-images.githubusercontent.com/10406565/78502558-9f804600-7759-11ea-966a-c9c0a37a4172.png)
 * [ ] Change comments to have a parent comment and display comments as threads.
 * [ ] Allow voting (up/down) on comments.