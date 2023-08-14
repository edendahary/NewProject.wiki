Welcome to the NewProject wiki!
![DASHBOARD](https://i.imgur.com/kHRv9K5.png)

The' Dashboard' is a key part of our web application, responsible for displaying and managing event-related data. This Angular component fetches data from various sources, such as NASA and a simulator, and presents it in a user-friendly manner.

Key Features:

Real-Time Updates: The component automatically fetches recent event data from the server every 10 seconds, ensuring users are up-to-date with the latest information.

Interactive Charts: It dynamically generates charts using Chart.js to visualize event distribution and priority, providing valuable insights.

Data Filtering and Searching: Users can easily filter and search through the data based on date ranges, specific columns (like event name, date, etc.), or a combination of both.

Data Sources: The component pulls data from NASA, Sun, and the simulator, processing the information for meaningful presentation.

Loading State: The component provides visual feedback to users by indicating the loading progress when fetching data.

Flexible Design: Users can interact with the dashboard using the search functionality, clear filters, and view data based on their preferences.

By leveraging the power of Angular, Chart.js, and other tools, this component offers a comprehensive and interactive way to explore and analyze event data, making it a valuable tool for our application users.

![SUN](https://i.imgur.com/t0L4B1D.png)

The 'Sun' is another Angular component within our application, focused on presenting detailed information about the sun, including sunrise, sunset, current state, transit, and sunspot images. This component leverages Axios for fetching data from a server endpoint related to sun details.

Key Features:

Data Retrieval: The component fetches sun-related data from the server, including sunrise and sunset times, the current state of the sun, transit details, and sunspot images.

Real-Time Updates: Similar to the previous component, this component provides real-time updates, fetching data on component initialization and updating the UI with the latest sun details.

Sunspot Images: The component displays images of sunspots. It retrieves multiple URLs for sunspot images from the server and displays them if available.

Display of Sun Details: It presents various sun-related details such as sunrise and sunset times, current state, transit time, and altitude at transit.

Loading State: Like the previous component, it provides visual feedback to users by indicating the loading progress when fetching data.

Data Processing: The component extracts specific data from the server response, such as azimuth values, transit details, and the current state of the sun, for presenting in a user-friendly format.

By using Angular's capabilities and Axios for server communication, this component offers valuable insights into sun-related information, enhancing the overall experience for users interested in sun details.

![Asteroid](https://i.imgur.com/7ZLafL7.png)

The 'Asteroid' is an essential part of our web application, designed to analyze asteroid data obtained from a server endpoint. This Angular component offers features for filtering, searching, and visualizing the distribution of asteroid sizes over a given period. It utilizes Chart.js for chart rendering and Axios for making HTTP requests.

Key Features:

Data Retrieval: The component fetches asteroid data from the server, specifically focusing on data from the past month, and displays it for analysis.

Real-Time Updates: Similar to other components, it provides real-time updates by fetching the latest asteroid data on component initialization.

Asteroid Chart: The component visualizes the distribution of asteroid sizes over the past month using a line chart. Users can gain insights into the number of asteroids based on their sizes.

Data Filtering and Searching: Users can filter and search through the asteroid data based on different criteria, such as asteroid name, year, and absolute magnitude (size).

Loading State: Like the previous components, it provides visual feedback to users by indicating the loading progress when fetching data.

Chart Rendering: The component leverages Chart.js to render the asteroid size distribution chart. It ensures that the chart is dynamically updated when the user interacts with filtering and searching.

By using Angular, Chart.js, and Axios, this component offers a valuable tool for users to explore, analyze, and gain insights from asteroid data, particularly focusing on the distribution of sizes over a specific period.
