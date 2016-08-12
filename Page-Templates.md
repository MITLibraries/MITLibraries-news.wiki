Which page template does what?

## "Load More" buttons

Pages which have a list of news cards frequently feature a "Load More" button at the bottom (in place of traditional pagination). Those buttons load the next batch of content via Javascript, loading a hidden set of pages. The mapping is:

| Page | Template | Loads URL | Template | 
|------|----------|-----------|----------|
| Archive | archive.php | `/news/more-archives/` | additionalPosts-archives.php |
| Category | category.php | `/news/add-posts-category/` | additionalPosts-cat.php |
| Index | index.php | `/news/test/` | additionalPosts.php |
| Bibliotech | page-bibliotech.php | `/news/add-bibliotech-posts/` | additionalPosts-biblio.php |
| Events | page-events.php | `/news/add-posts-events/` | additionalPosts-events.php |
| News | page-news.php | `/news/more-news-stories/` | additionalPosts-news.php |
| Search | search.php | `/news/search-results/` | additionalPosts-search.php |
| Test | test-template.php | `/news/test/` | additionalPosts.php |
