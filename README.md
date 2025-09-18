```py
import requests
import json

# Replace with your YouTube Data API v3 key
API_KEY = 'your_api_key_here'

def search_videos_by_artist(artist_name, max_results=10):
    search_url = 'https://www.googleapis.com/youtube/v3/search'
    params = {
        'part': 'snippet',
        'q': f'{artist_name} official music video',
        'type': 'video',
        'maxResults': max_results,
        'key': API_KEY,
        'order': 'viewCount',
        'videoCategoryId': '10'  # Music category
    }
    
    response = requests.get(search_url, params=params)
    data = response.json()
    
    videos = []
    for item in data.get('items', []):
        video_id = item['id']['videoId']
        # Fetch view count for each video
        stats_url = 'https://www.googleapis.com/youtube/v3/videos'
        stats_params = {
            'part': 'statistics',
            'id': video_id,
            'key': API_KEY
        }
        stats_response = requests.get(stats_url, params=stats_params)
        stats_data = stats_response.json()
        
        if stats_data.get('items'):
            view_count = stats_data['items'][0]['statistics']['viewCount']
            title = item['snippet']['title']
            videos.append({
                'title': title,
                'video_id': video_id,
                'views': int(view_count)
            })
    
    # Sort by views descending
    videos.sort(key=lambda x: x['views'], reverse=True)
    return videos

# Example: Search for videos by African artists (you'd loop over a list of artists)
artists = ['Rema', 'Saad Lamjarred', 'Aya Nakamura', 'Master KG']
all_videos = []
for artist in artists:
    all_videos.extend(search_videos_by_artist(artist))

# Print top results
for video in sorted(all_videos, key=lambda x: x['views'], reverse=True)[:10]:
    print(f"{video['title']}: {video['views']:,} views[](https://youtube.com/watch?v={video['video_id']})")
```
