# Create app from scratch

1. Install the latest versions of `next`, `react`, and `react-dom`
1. Create an app folder
1. Inside the app folder, create a `layout.jsx` file and add 
   a React component similar to the one shown in the docs.
   (It should include `html` and `body` elements, receive
   a `children` prop, and render the `children` in the `body
   element.)
1. Inside the app folder, create a `page.jsx` file and add
   a React component that returns some simple HTML. Again, you
   can refer to the docs, but don't copy/paste the example component
   there!
1. Run the dev server either by adding the `scripts` to your `package.json`
   file as we saw in the last scrim, OR simply run `next dev` in the terminal.

# Adding a new page to our site

1. Create a new directory as a child of the app directory. Call it "about"
1. Inside that new "about" directory, create a new file called "page.jsx"
1. Export a React component that renders any kind of element. An `h1` for example.
1. In the mini browser, type `/about` in the URL bar and hit enter. See what happens!