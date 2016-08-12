Which page template does what?

## "Load More" buttons

Pages which have a list of news cards frequently feature a "Load More" button at the bottom (in place of traditional pagination). Those buttons load the next batch of content via Javascript, loading a hidden set of pages. The mapping is:

| Page | Template | Loads URL | Template | 
|------|----------|-----------|----------|
| Archive | archive.php | `/news/more-archives/` | additionalPosts-archives.php |
| Category | category.php | `/news/add-posts-category/` | additionalPosts-cat.php |
| Index | index.php | `/news/test/` | ?? |
| Bibliotech | page-bibliotech.php | `/news/add-bibliotech-posts/` | ?? |
| Events | page-events.php | `/news/add-posts-events/` | ?? |
| News | page-news.php | `/news/more-news-stories/` | ?? |
| Search | search.php | `/news/search-results/` | ?? |
| Test | test-template.php | `/news/test/` | ?? |
