Welcome to Next.js! 🤩



We’re kicking off our journey with Fundamentals of Next.js — the first step toward mastering one of the most powerful React frameworks in today’s web development world.

In this module, you’ll discover why Next.js is a game-changer compared to plain React, learn how pre-rendering works, and get hands-on by building your very first Next.js app. From routing (basic, nested, dynamic, and even catch-all!) to understanding React server components, you’ll explore the core concepts that make Next.js stand out.



By the end, you’ll also be comfortable with navigation, group routing with layouts, and styling with built-in CSS modules. This module sets the foundation you’ll need to unlock all the advanced features coming up later in our Next.js journey.

## 51-1 Let's start our journey with Next.js
- Next.js The React FrameWork for the web used by some of the worlds largest companies
### React With Super power
![alt text](image.png)
- 1 Built in optimizations
When we build a React project and use images without proper optimization, the site can load slowly, so we usually need third-party tools for image optimization. ✅
Next.js, however, automatically optimizes images with its built-in optimization features, which improves loading time.

- 2 Next level Data Fetching
In React we typically fetch data with useEffect, but Next.js makes data fetching easier and more flexible.
- 3  React serer component
Next.js supports React Server Components, allowing better performance and smaller client bundles.
- 4 pre rendering (ssg = static side generation +ssr = server sid rendering)
In a standard React app, many JavaScript files are sent from the server to the browser, which then combines them with HTML to render the site—this is less SEO-friendly.
✅ Next.js can pre-render content at build time, generating static HTML for better performance and SEO.
Pre-rendering works in two ways:

SSG (Static Site Generation)

SSR (Server-Side Rendering)

- 5 Powerful routing and layouts
With React we install and configure react-router-dom, but in Next.js you simply create folders and files to define routes, and layouts are easier to manage.

- 6 server actions for data mutation
Next.js includes Server Actions, which let you handle data updates directly on the server.

- 7 Next.js provides Route Handlers to manage both frontend and backend logic in the same project.
- vercel all actions combine and create nextjs  so 
next js  is a product of vercel
![alt text](image-1.png)

## 51-2 Why Next.js? The competitive edge of Next.js over React.js
- React is a library not includes all necessary dependency and features
- Nextjs is a framework that includes all necessary  dependency and features
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
- performance 
 next.js is Blazingly fast because of pre rendering
 ### what is Rendering
  Rendering a webpage is the process of turning Html,css and javaScript
  code into an interactive page that website visitors expect to see
  ![alt text](image-5.png)

  ## 51-3 Clear concept of pre-rendering and client-side rendering

  ### 2 types of Rendering
  - 1 Pre Rendering
  - 2 Client site Rendering
  #### What is Client Side Rendering
 For example, when I search for a page in a regular React app, the browser first downloads a bundle of JavaScript files and the root HTML file.
The browser then uses those JavaScript files to create the HTML, CSS, and interactive elements, which are all combined and appended to the root <div> so I can see the content.

This process is called Client-Side Rendering (CSR) because the entire rendering happens in the browser, not on the server.
The server only sends the JavaScript bundle and the root <div>, and the browser does the rest.
  ![alt text](image-6.png)
 If I reload the page, the browser first shows a blank screen while it loads the JavaScript from the server.
Only after the JavaScript runs does the content appear.
Because the initial HTML sent from the server doesn’t contain the real content (just an empty <div>), this approach is not SEO-friendly—when you click View Page Source, you won’t see the actual text or data.

    #### What is Pre Rendering
  Pre-rendering means the server sends a ready-made HTML file directly to the browser, so the content is visible immediately.
    - how is it ?
When we build and deploy the project, Next.js (or another framework) generates static HTML pages during the build process and stores them on the server or hosting platform.
When a user requests a page, that pre-generated HTML is sent straight to the browser.

Because the HTML is already prepared on the server, pages load faster and are more SEO-friendly.

![alt text](image-7.png)

All the HTML content is visible when you choose View Page Source,
and this is SEO-friendly because the content is generated and stored at build time.