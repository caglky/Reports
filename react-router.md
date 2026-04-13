## React-Router 

In modern web development, creating fast and interactive user interfaces has become essential. Traditional web applications rely on reloading the entire page whenever the user navigates to a different section. However, this approach can lead to slower performance and a less smooth user experience. To overcome these limitations, developersuse modern frameworks such as React, a new approach Single Page Application (SPA) has become widely used. SPAs improve performance by loading a single HTML page and dynamically updating the content without reloading the entire page. In order to manage navigation in such applications, different routing startegies are used. Unlike tradional server-side routing, modern applications odten rely on client-side routing, where navigation is handled withing the browser using JavaScript. 

This report explores the concept of SPA, explains the differences between client-side and server-side routing, and examines how React Router is used to implement efficient navigation in React applications. Additionally, itdiscusses what happns when the URL changes in a React-based applications.

## Single Page Applications (SPA)

A Single Page Application is a type of web applications that loads a single HTML page and dynamically updates its content as the user interacts with it. Unlike traditional web applications, SPAs do not reload the entire page when navigating between different sections. Previously, each user action, such as clicking a link, send a request to the server, which returns a new HTML page. In contrast, a SPA loads the page only once. After that, Javascript framework like React handle all updates by modifying the existing page content. This means that navigaton withing the application is faster and smoother. As a result, SPAs provide a more responsive and seamless user experience.

## Client-Side VS Server-Side

Routing is the process of determining what content should be displayed when a user navigates to a different URL. There are two main types of routing in web applications: server-side routing and client-side routing. 
In server-side routing, every time a user navigates a new page, a request is sent to the server. The server processes the request and returns a completely new HTML page. As a result, the browser reloads the page each time, which can lead to slower performance and interruptions in the user experience. 
In contrast, client-size routing is handled entirelt within the browser using JavaScript. Instead of requesting a new page from the server, the application dynamically updates the content by rendering different components. The URL may change, but the page itself is not reloaded.
Client-side routing is a fundamental feature of SPA. It allows faster navigattion, reduces server load, and provides a smoother and more interactive user experience.
In React applications, client-side routing is typically implemented using libraries such as React Router, which maps different URLs to specific components.

## Why do we use React Router? 

React Router is used to enable navigation between different views in a React application without reloading the page. Since React applications are typically built as SPA, traditional navigation methods are not suitable.
React Router simplifies this process by allowing developers to define routes that map specific URLs to specific components. When the URL changes, React Router automatically renders the corresponding component without sending a new request to the server.
This improves both the performance and the user experience by providing fast and seamless navigation within the application.

## What Happens When The URL Changes In React?

In a React application, when the URL changes, the page is not reloaded. Instead, the change is handled on the client side using React Router. React Router listens to chanages in the browser's URL and determines whivh component should be displayed. When a new URL is detected, it matches the currently displayed component with the appropriate one, such as country detail component.
This process happens instantly in the browser, without refreshing the page, which makes the application faster and provides a smoother user experience. 

## Conclusion 

In conclusion, modern web applications have evolved significantly with the introduction of SPA architecture. Unlike web applications, SPA's provide a faster and more seamless user experience by avoiding full page reloads and dynamically updating content within the browser. 
Client-side routing plays a key role in enabling this behavior by allowing navigation without requesting new pages from the server. Compared to server-side routing, it offers better performance and a smoother interaction for users. 
React Router is an essential tool in React applications, as it simplifies the implementation of client-side routing by mapping URLs to components. It ensures that when the URLschanges, the correct component is rendered without reloading the page.
Overall, the combination of SPA architecture, client-side routing and React Router allows developers to build efficient, fast and user-friendly web applications. 