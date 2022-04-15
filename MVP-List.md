# Minimum Viable Product Feature List

- [Minimum Viable Product Feature List](#minimum-viable-product-feature-list)
  - [1 | Hosting on Heroku](#1--hosting-on-heroku)
  - [2 | A production README](#2--a-production-readme)
  - [3 | User Accounts & Authentication](#3--user-accounts--authentication)
  - [4 | Essentials](#4--essentials)
  - [5 | Post Pictures](#5--post-pictures)
  - [6 | Follows](#6--follows)
  - [7 | Landing Page & Home Feed](#7--landing-page--home-feed)
  - [8 | Profile Page](#8--profile-page)
  - [9 | Comments](#9--comments)
  - [BONUS | Tags](#bonus--tags)
  - [BONUS | Galleries](#bonus--galleries)
  - [BONUS | Discover](#bonus--discover)
  - [BONUS | Search](#bonus--search)
  - [BONUS | Notifications](#bonus--notifications)

## 1 | Hosting on Heroku

*[Heroku Link](https://www.heroku.com/)*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 0.5 days      | tdb      | pending |

- [x]  Create rails project
- [x]  Git repo
- [ ]  Upload rails project to Heroku

___

## 2 | A production README

*[GitHub Repo](https://github.com/jacobbenowitz/5000px/)*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 0.5 - 1 days  | tbd      | pending |

- [ ]  Brief explanation of what the app is and does
- [ ]  Link to live site
- [ ]  Discussion of technologies used
- [ ]  Delve deep into ~2 features that show off your technical abilities. Discuss both the challenges faced and your brilliant solutions.
- [ ]  Code snippets to highlight your best code (markdown code snippets, NOT screenshots)
- [ ]  Table of Contents with anchor headers

___

## 3 | User Accounts & Authentication

*[Create, Read, Update, Destroy]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 2 days        | tbd      | pending |

- [ ]  Users can create new account and login with credentials
- [ ]  **User authentication**
- [ ]  **Guest/demo login option**
- [ ]  [User can create an account with Google](https://developers.google.com/identity/sign-in/web/sign-in)
- [ ]  Users can edit their account details
  - [ ]  username, first and last name, email, bio, social links, profile image, banner image, birthday, and gender
  - [ ]  Bonus: cameras, lenses, membership
- [ ]  Adequate styling
  - [ ]  [Login page](https://500px.com/login)
  - [ ]  [Signup page](https://500px.com/signup)
- [ ]  Smooth, bug-free navigation
  - [ ]  Creating a new account
  - [ ]  Logging in
  - [ ]  User settings page, forms
- [ ]  Adequate and appropriate seeds to demonstrate the feature

___

## 4 | Essentials

*[Create, Read, Update]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 2 days        | tbd      | pending |

**The essential components are:**

1. Dynamic modals
2. Main header, navigation menu and the footer
3. Grid layout templates (CSS)
  
<br>

- [ ]  **Dynamic modals**
  - [ ]  Error message modal (smaller, near header)
    - [ ]  Show all errors including message if user clicks link to an unfinished feature
    - [ ]  Followers and following lists
    - [ ]  Discount modals (Upgrade now on top of home feed)
- [ ]  **Main navigation header**
  - [ ]  Site logo**
  - [ ]  Navigation links:
    - [ ]  Dropdowns: Discover, Licensing
    - [ ]  Links: NFT Vault, Memberships, Quests, Blog
  - [ ]  **Search bar**
  - [ ]  Icons:
    - [ ]  User account (dropdown)
    - [ ]  Profile, Portfolio, Galleries, Liked photos, Settings, Logout, Messenger, Notifications
  - [ ]  Upload photo button**
- [ ]  **Grid layout templates (CSS)**
  - [ ]  Responsive masonry full-width layout for images
    - [ ]  Desktop: 6 wide max, 4 min
    - [ ]  Tablet: 3 wide
    - [ ]  Mobile: 2 wide, 1 min (mix of both)
  - [ ]  Card carousel: Featured photographers (home feed)
  - [ ]  2 and 3 wide full-width image galleries for featured content (home feed)
- [ ]  Adequate styling
  - [ ]  Desktop
  - [ ]  Tablet
  - [ ]  Mobile
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

___

## 5 | Post Pictures

*[Create, Read, Update, Destroy]*

| Time Allotted | Deadline | Status  |
| ------------- | -------- | ------- |
| 1 day         | tbd      | pending |

- [ ]  **Users can upload and post pictures**
- [ ]  **Users can view pictures**
- [ ]  **Users can edit and delete their own photos**
- [ ]  Adequate styling
  - [ ]  Image viewer on show page
  - [ ]  Image uploader and editor
  - [ ]  Fullscreen option
  - [ ]  Details below image
    - [ ]  Profile info
    - [ ]  Picture details
      - [ ]  Camera settings with icons
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

___

## 6 | Follows

*[Create, Read, Destroy]*

| Time Allotted | Deadline | Status  |
| ------------- | -------- | ------- |
| 1 day         | tbd      | pending |

- [ ]  **Users are able to follow other users**
  - [ ]  View follower’s photos in your home feed
- [ ]  **View count of total followers and total following**
- [ ]  **View list of all followers and following** (modal)
  - [ ]  Able to follow or unfollow each user (button)
- [ ]  Adequate styling
  - [ ]  Follow and unfollow buttons
  - [ ]  Followers and following lists (modals)
  - [ ]  Total count components on profile page
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

____

## 7 | Landing Page & Home Feed

*[Create, Read, Destroy]*

| Time Allotted | Deadline | Status  |
| ------------- | -------- | ------- |
| 4 day(s)      | tbd      | pending |

- [ ]  **Guest landing page**
  - [ ]  Hero image with H1, tagline, sign up button
  - [ ]  What makes us different
    - [ ]  *Change this to info about the project*
  - [ ]  Get the app
  - [ ]  Editors Choice
  - [ ]  Join our community today
- [ ]  **User Home Feed**
  - [ ]  Upgrade now banner / modal
  - [ ]  Featured users carousel, cards have:
    - [ ]  3 featured photos in a row
    - [ ]  Profile image, name, location
    - [ ]  Follow button
  - [ ]  Followed users content
    - [ ]  Recent posts
    - [ ]  Recent galleries
  - [ ]  Explore the community, cards have:
    - [ ]  Icon symbolizing collection
    - [ ]  Collection name
    - [ ]  Collection short description
    - [ ]  Masonry grid of 4 photos
    - [ ]  Photography credit below card, each name links to profiles on site
- [ ]  Adequate styling
  - [ ]  Landing page: desktop
  - [ ]  Landing page: mobile
  - [ ]  Home feed - signed in: desktop
  - [ ]  Home feed - signed in: mobile
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

___

## 8 | Profile Page

*[Create, Read, Update, Destroy]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 2-3 days      | tbd      | pending |

- [ ]  **Users have a profile page**
  - [ ]  Profile image
  - [ ]  Banner image
  - [ ]  :ocation (city, country)
  - [ ]  Follow button
  - [ ]  Bio
  - [ ]  Followers
  - [ ]  Following
  - [ ]  Total likes (user’s content)
  - [ ]  Social links
- [ ]  **Nav menu for user’s:**
  - [ ]  Photos (default)
  - [ ]  Galleries
  - [ ]  Licensing
- [ ]  Adequate styling
  - [ ]  Banner image and profile image
  - [ ]  User’s details
  - [ ]  Follow button
  - [ ]  Display user’s photos in masonry grid
  - [ ]  lazy load scroll
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

___

## 9 | Comments

*[Create, Read, Destroy]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 1 day         | tbd      | pending |

- [ ]  **Users are able to comment on photos**
- [ ]  Users are able to delete their comments
- [ ]  Comments appear on the image show page

___

## BONUS | Tags

*[Create, Read, Destroy]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 1 day(s)      | tbd      | pending |

- [ ]  **Show tags on image page and they are searchable**
  - [ ]  Custom tags
  - [ ]  Category tags
- [ ]  Adequate styling
  - [ ]  When uploading new photo (form)
  - [ ]  When viewing on photo show page or gallery
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

## BONUS | Galleries

*[Create, Read, Update, Destroy]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 2 day(s)      | tbd      | pending |

- [ ]  **Allow users to create, edit, update, destroy collections of their images in a gallery format**
- [ ]  Galleries have:
  - [ ]  Name
  - [ ]  Description
  - [ ]  Hero photo
  - [ ]  Profile info
  - [ ]  Share buttons
  - [ ]  List of photos
- [ ]  Adequate styling
  - [ ]  Hero image max width
  - [ ]  Profile info
  - [ ]  Full screen masonry grid
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

## BONUS | Discover

*[Create, Read, Destroy]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 2 day(s)      | tbd      | pending |

- [ ]  **Discover sections include:**
  - [ ]  Popular photos
  - [ ]  Upcoming photos
  - [ ]  Fresh photos
  - [ ]  Editors’ Choice
  - [ ]  Galleries
- [ ]  Adequate styling
  - [ ]  Full-width galleries of curated content
  - [ ]  Discover page name
  - [ ]  Discover page tagline
  - [ ]  Discover nav menu with links to all other sections
  - [ ]  Dropdown filters:
    - [ ]  Categories
    - [ ]  Photographers
- [ ]  Lazy-load scroll
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

## BONUS | Search

*[Read, Update]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| 2 day(s)      | tbd      | pending |

- [ ]  **Search bar in header and on search results page, search for:**
  - [ ]  usernames
  - [ ]  tags
  - [ ]  collections
  - [ ]  discover pages
  - [ ]  locations
- [ ]  Adequate styling
  - [ ]  Search bar in header
  - [ ]  results are in full-width gallery format
  - [ ]  search query shown at top of results inside of large search bar
  - [ ]  related searches
  - [ ]  count of all results
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature

## BONUS | Notifications

*[Create, Read, Destroy]*

| Time Allotted | Deadline | Status  |
| :------------ | :------- | :------ |
| _ day(s)      | tbd      | pending |

- [ ]  **Send notifications to each user on account activity**
- [ ]  Adequate styling
- [ ]  Smooth, bug-free navigation
- [ ]  Adequate and appropriate seeds to demonstrate the feature
