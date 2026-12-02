![Mahmut Efe Cün, full-stack developer in Samsun, Türkiye. A printed receipt lists inventory, orders and reporting.](./profile-cover.svg)

[Featured project](#featured-project) · [Retail software](#retail-software) · [My toolkit](#my-toolkit) · [Get in touch](#get-in-touch)

## Hey, I'm Efe 👋

The last item on a shelf makes for an interesting software problem. The warehouse sees a quantity, the person packing an order needs to know if it’s actually there, and the store manager wants to know when to reorder. All three are looking at the same product. They need three different answers.

I’m a full-stack developer from Samsun, Türkiye, with **7 years of experience** building web applications. I like working on that entire path, from the SQL record that holds a stock movement to the screen someone checks in the middle of a shift. Most of my work revolves around inventory, retail operations, and the tools teams use behind the counter.

## Featured project

### 📦 Stock & Inventory Management System

One question shaped this project: **if I opened the dashboard before the store opened, what would I need to act on first?** An item below its stock threshold deserves attention immediately. A slow-moving category tells a different story and belongs in a report. I gave each its own view.

| The dashboard | Stock alerts |
| --- | --- |
| [![Inventory dashboard with summary cards and charts](https://raw.githubusercontent.com/efecun-dev/stok-envanter-yonetim/main/screenshots/dashboard.png)](https://github.com/efecun-dev/stok-envanter-yonetim/blob/main/screenshots/dashboard.png) | [![Stock levels and products requiring attention](https://raw.githubusercontent.com/efecun-dev/stok-envanter-yonetim/main/screenshots/stock.png)](https://github.com/efecun-dev/stok-envanter-yonetim/blob/main/screenshots/stock.png) |

- **On the product page** you can find the SKU, barcode, price, tax rate, category, and stock level in one place.
- **On the dashboard** products that cross their stock threshold surface as alerts. The movement history helps explain how the count changed.
- **In reports** stock turnover and category distribution give context to the totals. A category can hold a large share of inventory even when its products move slowly.

I built the app with **Node.js, Express, EJS, and MySQL**. EJS partials keep the tables and navigation consistent across screens. Roles control access to protected routes, and a nightly SQL backup gives the database a recovery point.

[Explore the source code](https://github.com/efecun-dev/stok-envanter-yonetim) · [View the product catalog](https://github.com/efecun-dev/stok-envanter-yonetim/blob/main/screenshots/products.png) · [Open the reporting screen](https://github.com/efecun-dev/stok-envanter-yonetim/blob/main/screenshots/reports.png)

## Retail software

**Orders at the branch.** A missing item changes what can go in the bag. When I design an order panel, I want the person packing it to see which line needs attention while keeping the rest of the order in view. That detail matters more on a busy shift than another chart on the home screen.

**Stock and price updates.** A price is more useful when you can tell which branch it came from and how recently it was checked. Connecting a store database to a web application has made me pay close attention to how a screen handles the gap between two updates.

**ERP and CRM tools.** I’m interested in the handoffs between screens. If someone finds a customer, opens an order, then returns to a filtered list, they should be able to pick up where they left off. Those small decisions shape how I build admin interfaces in React and Next.js.

## My toolkit

| Part of the application | Tools I reach for | What I use them for |
| --- | --- | --- |
| Interface | Next.js, React, Tailwind CSS, EJS | Interactive order panels, filterable lists, and server-rendered product views |
| Application | Node.js, Express, REST APIs | Request handling, session authentication, and role-based permissions |
| Data | MySQL, PostgreSQL, Redis | Relational records, reporting queries, and caching |
| Deployment | Ubuntu, Nginx, PM2 | Routing traffic, managing Node processes, and reading application logs |
| Development | Git, GitHub, Postman, Thunder Client | Reviewing changes and checking API responses during development |

## Around my GitHub

[Public repositories](https://github.com/efecun-dev?tab=repositories) · [Certificates](https://github.com/efecun-dev/certificates)

## Get in touch

If you’re building a stock system, an order dashboard, or a tool your team keeps open all day, I’d love to hear which part of the workflow turned out to be the hardest.

[LinkedIn](https://www.linkedin.com/in/efecun-dev) · [mecgithub@gmail.com](mailto:mecgithub@gmail.com)
