Detailed Project Documentation
1. Project Overview
Iconstock is primarily an educational icon-catalog and marketplace website.

The README describes the project only briefly as a website for static and animated icons: README.md.

The implemented public experience includes:

A home page with static/animated icon entry points
Eight icon categories
Static and animated icon listings
Filled, lined, and colored style filters
Name-based search
Icon detail and download pages
Browser-based canvas customization
Registered-user and registered-developer profiles
A logged-in forum with questions and answers
A contact form
An administration panel
The commercial or marketplace concepts shown in the interface—payments, ratings, and premium customization—are not implemented as complete systems. There is no checkout, order-processing workflow, payment gateway, or persistent rating table.

2. Project Structure
The project is a collection of independent PHP pages rather than a framework-based application.

Public website
index.php: Home page and login/registration/contact dialogs
header.php: Shared navigation and account UI
footer.php: Shared footer
server.php: Public registration, login, and contact submissions
category.php: Category selection
static_product.php: Static icons
animated_product.php: Animated icons
searchResult.php: Name search
fillter.php: Style-filter routing
iconDetail.php: Logged-in icon details and download
custom_icon.php: Canvas-based customization
forum.php: Forum question listing
faq.php: Question and answer handlers
message.php: Individual forum question and answers
developers.php: Developer directory
developerProfile.php: Public developer profile
developerPersnalProfile.php: Logged-in developer item management
add_design.php, insert.php, edit.php, update.php, and delete.php: Developer icon CRUD
Category pages
The category pages follow a similar database-query/render pattern:

social-media.php
shape.php
arrow.php
ecommerce.php
database.php
file.php
accessories.php
food.php
Administration
The separate adminpanel/ area contains:

Admin login and registration
Dashboard statistics
User/developer listings
Contact-message listing
Icon listing
Icon insertion and attempted deletion
Outdated edit implementation
The admin area is not integrated through the public application’s routing system.

Assets
images/: Catalog and interface images
js/: Search autocomplete behavior
scripts/: Nicepage-generated form processor and diagnostics
PHP, CSS, and JavaScript are kept mainly at the project root.
3. Technologies and Their Usage
PHP
Used for:

Sessions
Form handling
Authentication
Direct MySQL queries
HTML rendering
Redirects
Developer and forum operations
Administration
MariaDB/MySQL
The database connection is made with mysqli_connect() in many independent PHP pages.

The supplied dump defines and populates:

user
item
admin
contact_us
forum_q
forum_answer
It is provided in iconstock_db.sql.

HTML and CSS
The interface is predominantly generated Nicepage HTML, with reusable custom CSS files and inline styles. This gives the project a custom visual style but makes it difficult to maintain consistently.

JavaScript and jQuery
JavaScript provides:

Search autocomplete suggestions
Nicepage UI behavior
Modal-style login/registration dialogs
HTML5 Canvas icon manipulation
Client-side image downloads
The autocomplete in script.js is a limited, static suggestion list. The submitted search still uses PHP and the database.

HTML5 Canvas
custom_icon.php allows logged-in users to preview effects such as grayscale, blue/green/yellow tones, brightness, blur, and shadows. It can generate a downloadable canvas image.

4. Application Workflow
A visitor starts at index.php.
The header shows login/registration controls or the active username.
Registration or login submits to server.php.
Session state determines access to:
Icon details
Customization
Forum access
Developer management
Categories are resolved to database i_cat values.
Static/animated pages filter by i_type.
Filter pages map labels such as “Filled” to stored values such as f.
Search queries use the icon name.
Selecting an icon opens iconDetail.php.
Logged-in users may download or customize icons.
Developer accounts may add, edit, or delete their catalog entries.
Forum questions and answers are stored in separate database tables.
Admin users can log into the separate adminpanel/ interface and view/delete data.
5. Backend Explanation
The backend is procedural PHP and does not use a framework or MVC architecture.

Common patterns include:

session_start() for authentication state
mysqli_connect() on individual pages
Direct mysqli_query() calls
Direct HTML rendering of query results
POST/GET parameters used to select operations
header('Location: ...') redirects
Duplication of database credentials and SQL logic
The public backend server.php implements:

Regular-user registration
Developer registration
Login
Contact submission
The developer backend implements item insertion and updates in insert.php, update.php, and delete.php.

The forum backend faq.php inserts questions and answers and associates them with the logged-in user ID.

The admin backend adminserver.php implements separate administrator registration and login.

6. Frontend Explanation
The frontend is a server-rendered PHP interface with CSS and JavaScript enhancements.

Implemented frontend areas include:

Responsive Nicepage-generated pages
Login, registration, contact, and profile dialogs
Category cards
Icon grids
Style-filter controls
Search autocomplete
Developer cards and design previews
Forum question and answer cards
Canvas editing controls
Admin sidebar and iframe layout
Several presentation elements are placeholders or misleading:

The icon detail page displays a rating heading but no implemented rating system
“Premium” background customization actions display alerts rather than payment enforcement
Download behavior is browser-side
Some category and developer preview layouts assume fixed image dimensions
Several navigation elements are styled buttons or anchors with incomplete destinations
The top search icon redirects to Google rather than directing strictly through the PHP search workflow in one interaction path
Some commented-out HTML and legacy variants remain in the source
7. Database Design and Operations
The database dump represents a small relational schema.

user
Stores:

Name and username
Plain-text password
Email
Mobile number
Developer biography
User type: regular (r) or developer (d)
item
Stores:

Icon name and description
Image filename
Category code
Type: static (s) or animated (a)
Style: filled (f), lined (l), or colored (c)
Developer name
admin
Stores administrator names, email, and MD5-hashed password values.

contact_us
Stores contact messages and a foreign-key relationship to user.

forum_q
Stores forum questions and their user ID.

forum_answer
Stores answers, linked to both forum questions and users.

Database operations include:

Reads for catalog, search, filtering, profiles, and statistics
Inserts for registration, contacts, icon records, and forum messages
Updates for developer icon editing
Deletes for icons and users
Foreign keys
Only contact_us, forum_answer.que_id, and forum_answer.uid have declared foreign-key relationships in the dump. forum_q.uid and item.dev_name are not represented by enforced foreign keys.

Notable schema issues
item.i_img stores a filename, not an uploaded file or binary data
Item updates depend on file-name input and do not upload files
mobile_no uses an integer column, which is unsuitable for arbitrary phone formatting
contact_us.email is limited to 10 characters in the dump
The schema contains sample credentials and sample user data
No migrations or schema-version framework is present
8. Security and Configuration
Hardcoded configuration
Database credentials are repeated as:

Host: localhost
User: root
Password: empty
Database: iconstock_db
This configuration expects a local XAMPP-style MariaDB setup and is not suitable for production without environment-based configuration.

Authentication
Public users use a PHP session containing username
Developers are distinguished through u_type = 'd'
Administrators use a separate adminuser session
Protected forum/detail pages check for session presence
Developer item-management pages include partial type and ownership checks
Major security weaknesses
SQL queries are constructed by concatenating GET/POST values
Public passwords are stored in plain text
Administrator passwords use MD5
No prepared statements are used consistently
No CSRF tokens protect forms or deletes
No server-side role authorization is applied uniformly
No password-strength or robust input-validation policy exists
File fields do not implement actual server-side image uploads
Several delete handlers accept POST IDs without strong authorization
The database dump contains real-looking sample credentials and personal values
No secure session flags or production error handling are configured
The application can expose database errors or redirect inconsistencies under malformed input
Configuration inconsistency
Some files clearly belong to another project or are outdated:

adminpanel/edit.php connects to a covictory database and queries a product table
save_content.php expects a $conn variable and a blog table that are not part of the supplied schema
customize.php is a server-side image transformation prototype that is not the main canvas customization flow
iconDetail_old.php and custom_icon - Copy.php appear to be duplicate or legacy variants
These files should not be assumed to be active application features.

9. Testing
No automated test suite was found.

There are no repository-visible:

PHPUnit tests
JavaScript test framework
Integration tests
Browser/E2E tests
CI workflow
Test database configuration
Database fixtures or migration tests
Linting or formatting configuration
The project is manually testable only through a configured Apache/PHP/MySQL environment.

No database, server, or browser testing was performed during this review. The final determination is therefore based on static source-code inspection and the supplied SQL dump.

Verified working code patterns
Based on source tracing, these appear implementable when MariaDB and PHP are correctly configured:

Catalog and category reads
Static/animated filtering
Search by name
Public login and registration
Session-protected detail and forum pages
Contact submission for logged-in users
Forum question/answer insertion
Developer icon insertion, editing, and deletion
Separate admin login
Admin dashboard counts
Admin user, developer, icon, and contact listings
Admin icon/user/developer deletion
Incomplete or unreliable areas
Actual file uploads
Payment and premium features
Rating system
Automated admin edit flow
Saved image customization
Forum moderation
Contact responses
Strong authorization and ownership enforcement
Input validation and sanitization
Password security
Automated testing
Database migrations
Environment configuration
Search suggestions matching the complete catalog