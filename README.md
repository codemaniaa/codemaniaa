# Ali Hassan

I build web applications with React and Django. My latest work on AgriCare gives buyers and sellers a way to track orders and helps administrators investigate payment and delivery issues.

[Portfolio](https://portfolio-alee-hassan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ali-hassan-84920022b/)

## Selected projects

### [AgriCare](https://github.com/codemaniaa/AgriCare) · Agricultural marketplace

What happens when eight buyers try to order the last three units of a listing?

One of the PostgreSQL tests sends all eight requests at once. It checks that exactly three orders succeed and that the remaining stock is zero. The same suite covers simultaneous bids and duplicate chat rooms.

[Concurrency tests](https://github.com/codemaniaa/AgriCare/blob/main/backend/agricare/tests/test_concurrency.py) · [Auction service](https://github.com/codemaniaa/AgriCare/blob/main/backend/agricare/apps/auctions/services.py) · [Member dashboard](https://github.com/codemaniaa/AgriCare/blob/main/frontend/src/pages/DashboardPage.jsx)

### [Janoshi](https://github.com/codemaniaa/Janoshi-Restaurant-Dashboard) · Restaurant dashboard

A React prototype for managing a restaurant shift. It uses sample data to show how orders affect ingredient stock, table availability and sales reports.

[Order and inventory logic](https://github.com/codemaniaa/Janoshi-Restaurant-Dashboard/blob/main/src/contexts/RestaurantContext.jsx)

### [Timetable generator](https://github.com/codemaniaa/ai-timetable-project) · Python

I used a genetic algorithm to schedule 80 classes across five rooms. It penalizes clashes between teachers, rooms and sections, then exports a weekly timetable as HTML.

[Read the scheduling algorithm](https://github.com/codemaniaa/ai-timetable-project/blob/main/timetableGA.py)
