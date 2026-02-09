# My analysis on the performance of this app <!-- omit in toc -->

- intro
  - why performance is important

        Perfomance is important because it's going to lead how we can get attention of visitors so that we don't loose them

- hypothesis
  - what is wrong with the application

        The application is supposed to be a carousel of the data that we have. but there is no carousel what means that it doesn't do it's purpose

        Everything is hosted on a singular VPS, which has 2 CPU cores and 2Go of RAM. The VPS is located in Canada (North America).

            I also see images in the app. we must host images outside of the VPS so that it doesn't make our server heavy

            The VPS is located in Canada. We have to make sure that the VPS is near our visitors for better performance.

- tests and measurements
  - what metrics confirm your hypothesis

        It's too long to get the main content to appear in the browser because the server become heavy especially images

  - what tools you will use to measure/test

        i will click cmd + shift + C and go in performance and look for Largest Contentful Paint (LCP)


- solutions
  - what immediate programming solutions could fix the application

        The imediate programming solutions that i can make in order to fix the application is to make carousels and make images blur before the full reload so that we get at least something when the images is not fully loaded. that's the only thing i can do because I only have access to the application source code and the database and don't have access to the server that host the app


- conclusion
  - new measurements to confirm your solutions
  - what could be done in the future to improve the performances again

        In order to improve the performances again in the future I will host images somewhere else out of the VPS and the get save only the link in database.

        I can also used a managed database for a better performance but it will depend to how heavy is my database.

        I will use a VPS located near most of the visitors

        I will also make a good css for the application
  

