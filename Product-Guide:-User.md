> The "user guide" portion should describe what the system does and how to get it to do what it does -- relatively simple installation instructions, and the features content typical of a non-technical user's manual.

# Introduction

TigerTrade is a delightful and pleasant way to buy from and sell to members of the Princeton community, as a successor to the current [TigerTrade app](ttrade.tigerapps.org). Our application improves upon the old system in a number of ways:

**Semantic Search**: Currently, TigerTrade searches for exact word matches in listings, so searching "bicycle", for example, will not match "bike". Our application not only enables this kind of searching, but also does a fuzzy searching, so "cycle" will also match "bicycle". This casts a wider net so that you are more likely to find items that matter to you.

**Search Watching**: If the item you're searching for is not found, quickly create an alert to notify you as soon as a matching listing appears.

**Image Upload**: Images are a first-class part of TigerTrade. Users can upload up to 10 images, which are displayed elegantly with their listing. This allows fashion items and other highly-visual items to be given appropriate visual, as well as texual description.

# Quick Start

Users can simply navigate to [tigertra.de](https://www.tigertra.de/) to start using TigerTrade. Many features will require a login, which can be accessed after clicking the login button and signing in through CAS.

![login window](images/login.png)

# Walkthrough

## Listings

When a user first visits TigerTrade, they are presented with the listings view. In this view, users will be able to search, sort, view, and act on listings presented to them.

![the listings view, with a card expanded](images/listings.png)

1. **Search Bar**: TigerTrade will intelligently search for any listings in the app that match the user's query.
2. **Filter Bar**: The filter bar allows the user to further filter their query and modify their view of the listings. We further discuss the filter bar below.
3. **Listing Photos**: All photos are displayed as a horizontal gallery. Users can click on the photos to view larger versions of the thumbnails.
4. **Listing Actions**: Any actions the user may wish to take on an action are displayed here. The permalink button is for users who wish to copy a link to the individual listing to share with others.
5. **Listing Creation**:The user can create a listing by clicking the Floating Action Button on the bottom right. This opens a compose window, as described below.

### Filter Bar

![the expanded filter bar](images/filters.png)

In the expanded view of the filter bar, users can further parametrize their queries, setting whether to:
- Show only favorited posts 
- Bounds on creation dates for displayed posts
- Minimum and maximum prices
- Include already-sold listings in results

Users can additionally sort the results by:
- Most Recently Created
- Oldest
- Cheapest
- Most Expensive
- Soonest Expiration
- Furthest Expiration

### My Listings

Users receive slightly different information and options when viewing their own posts.

![my listings view](images/my-listings.png)

1. **My Listings vs Recent Listings**: The navigation menu allows for users to choose between viewing only their own posts or viewing all users' posts. 

2. **Actions**: Instead of having the option to Contact Seller, users can Edit, Delete, or Mark as Sold their own listings. 

### Compose Window

![the compose window for listings](images/compose-simple.png)

The Compose window allows the user to compose a new post or edit an existing one. The expiration date is automatically set to be one year from the current date, but the user can change that. The Compose window can be closed by clicking the "X" or minimized by clicking the top bar of the overlay. 

## Buy Requests

This view allows users to create and interact with requests to buy items. For example, if a user cannot find any bicycles in the system, they can create a buy request for bicycles and have sellers contact them. Users can also automatically "watch" their buy request, which creates a watched search from the title of their buy request.

This portion functions very similarly to the listings page, so we will be more brief in discussing the functionality below where the two sections behave the same.

TK IMAGE

1. **Search Bar**: Like with listings, users can search for buy requests that match the user's query.
2. **Filter Bar**: The filter bar here allows for users to expand the buy request cards and filter to see their favorites and completed buy requests. Unlike with listings, more granular filtering is not provided since we do not want to encourage users to be overly specific in their buy requests, in the hope of finding things close to what they were looking for.
3. **Buy Request Actions**: Like with above, any actions the user may wish to take on the buy request are displayed here.
4. **Buy Request Creation**: Like above, users can create buy requests by using the Floating Action Button or the menu option.

### Compose Window


## Watched Searches
