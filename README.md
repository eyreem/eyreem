![Meryem Mahamou — Full-stack developer](./banner.png)

I study at **1337 Benguerir (42 Network)** in Morocco. I started with C and C++. Now I build web apps with React and TypeScript. My favorite part is tracing what happens between a click and the server’s response.

**Open to full-stack internships** · [Connect on LinkedIn ↗](https://www.linkedin.com/in/meryem-mahamou-55b824372/)

## Selected projects

### [Campus room booking](https://github.com/eyreem/ft_trancedance_team)

`React` `TypeScript` `CSS` `PostgreSQL`

I built the admin pages for managing rooms, bookings and user accounts. I connected them to the API and helped design the database.

<details>
<summary>How I made tables fit on phones</summary>

One long email address could push the action buttons off the screen.

![Example of the same table before and after text wrapping. The Edit button is now visible.](./mobile-table.svg)

On small screens, I used a fixed table layout and let long text wrap inside each cell. I put the rules in our shared CSS so the fix applied to all the admin tables.

</details>

### CoreServe · HTTP server

`C++98` `HTTP/1.1` `Sockets` `Linux`

I built a web server with two teammates. I added checks for duplicate server names and changed how the server uses the `Host` header to route requests.

<details>
<summary>How does one server choose between two sites?</summary>

Two sites can share one IP address and port. The browser names the site it wants in the `Host` header.

![In this example, Host is photos.example. The server selects the photos site instead of the docs site.](./host-routing.svg)

A request can arrive in pieces. I changed the server to choose the site as soon as it has all the headers. For a file upload, the server can now load the right rules before the whole file arrives.

</details>

### ContainerForge · WordPress on Docker

`Docker Compose` `NGINX` `WordPress` `MariaDB`

I set up NGINX, WordPress and MariaDB in separate containers. I used Docker Compose to connect them on a private network.

<details>
<summary>What happens when a visitor opens a page?</summary>

NGINX receives the HTTPS request and passes it to PHP-FPM, which runs WordPress. WordPress reads the page content from MariaDB.

![NGINX passes a request to WordPress running on PHP-FPM. WordPress reads from MariaDB, which stores data on a volume.](./containers.svg)

I used a Docker volume for the database. This keeps the data when I replace the database container.

</details>

## What I’m learning

I’m learning how to design APIs and use AI to find test cases I might miss.
