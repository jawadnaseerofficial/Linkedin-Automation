# Linkedin-Automation

A Python package that enables automation of several LinkedIn post and comment-related actions. Currently, it supports:

Retrieving all comments on a post, including the latest two replies for each

Removing a comment or multiple comments using their URLs

Deleting comments made by specific users across multiple posts

The primary motivation for creating this tool was LinkedIn’s limitation on blocking users from commenting on page posts.

🚀 Installation
pip install linkedin-automator  

📒 Configuration

In your .env file, set the following:

LINKEDIN_EMAIL=...
LINKEDIN_PASSWORD=...
LINKEDIN_ACCESS_TOKEN=...
LINKEDIN_ACTOR_URN=...


See setup.md for instructions on obtaining these credentials.

🧩 Usage

Import and initialize:

from linkedin_automator import LinkedInAutomator  
  
auto = LinkedInAutomator()  

👀 Fetch Comments and Replies on a Post
# Retrieve comments and their recent replies  
comments_info = auto.get_comments('https://www.linkedin.com/feed/update/...')  

🗑️ Remove Comment(s) Using URL(s)
# Delete a single comment using its link  
auto.purge_comment_given_link('https://www.linkedin.com/feed/update/...')  

# Delete multiple comments  
comment_links = [  
    'https://www.linkedin.com/feed/update/...',  
    'https://www.linkedin.com/feed/update/...'  
]  
auto.purge_comments_given_links(comment_links)  

🔥 Remove Comments by Specific Users on Multiple Posts
profile_ids = ['abc-def-1999', 'ggref-please']  
post_urls = [  
    'https://www.linkedin.com/feed/update/...',  
    'https://www.linkedin.com/feed/update/...'  
]  
auto.purge_comments(post_urls, profile_ids)  

📃 Retrieve Recent Posts by a Company

Refer to the guide on how to get a company’s public_id.

auto.get_recent_posts(public_id='12345678', max_results=5)  
