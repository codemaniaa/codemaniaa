# Ali Hassan

**Full-stack developer · React, Django & PostgreSQL**

I build web applications for marketplaces and day-to-day business operations. I’m especially interested in what happens when several people try to buy the same item or bid at the same time.

[Portfolio](https://portfolio-alee-hassan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ali-hassan-84920022b/)

## Featured work

### [AgriCare](https://github.com/codemaniaa/AgriCare) · Agricultural marketplace

Farmers can list produce for direct purchase or auction. Buyers can place orders, bid and chat with sellers.

One problem I worked on was how to handle competing buyers. If eight requests arrive for the last three units, only three orders should succeed. The Django tests cover that case alongside simultaneous bids and duplicate chat rooms.

[Read the concurrency tests](https://github.com/codemaniaa/AgriCare/blob/main/backend/agricare/tests/test_concurrency.py) · [Explore the auction service](https://github.com/codemaniaa/AgriCare/blob/main/backend/agricare/apps/auctions/services.py)

### [Janoshi](https://github.com/codemaniaa/Janoshi-Restaurant-Dashboard) · Restaurant dashboard

A React prototype for managing a restaurant shift. The dashboard uses sample data to connect menu availability, inventory, orders and sales reports.

[Explore the shared state](https://github.com/codemaniaa/Janoshi-Restaurant-Dashboard/blob/main/src/contexts/RestaurantContext.jsx)

### [Timetable generator](https://github.com/codemaniaa/ai-timetable-project) · Python

A genetic algorithm schedules classes across rooms and time slots. It scores each timetable for conflicts and exports a weekly view for each section as HTML.

[Read the scheduling algorithm](https://github.com/codemaniaa/ai-timetable-project/blob/main/timetableGA.py)
