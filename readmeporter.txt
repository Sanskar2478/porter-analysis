What is this project?
Hey there! This project is all about diving deep into a real-world food delivery dataset (think DoorDash or UberEats style) to figure out how the platform is actually running. When you have nearly 200,000 orders to look at, you can start finding the hidden stories behind delivery delays, runner shortages, and popular food trends.

To keep things completely organized and easy to read, I’ve broken this workbook down into three simple stages:

Base Data: The master cleanup room. This sheet holds the raw data, but it’s been polished, missing pieces have been handled, and a few custom "helper columns" have been built to make time-tracking possible.

Basic Level Analysis: The big-picture overview. Here, we tackle fundamental questions like “Which hours are our absolute busiest?”, “Which days do people order the most?”, and “Where are most of our orders coming from?”

Medium Level Analysis: The operational deep-dive. This is where we look at the friction points—like whether delivery times slow down drastically when drivers are maxed out, and which types of restaurants give us the biggest financial ticket sizes.

 A Quick Map of the Raw Data
Every single row in this dataset represents one individual customer order from early 2015. Here is what we are tracking:

The Clock: Exactly when the order was placed (created_at) and when it hit the customer's door (actual_delivery_time). Both are tracked in UTC (Greenwich Mean Time).

The Location & Store: The regional market hub (market_id), the specific restaurant (store_id), the category of food (store_primary_category), and the method they used to order (order_protocol).

The Shopping Basket: Total items ordered, unique items (num_distinct_items), the highest/lowest priced items in the order, and the subtotal (tracked in cents—so 3441 just means $34.41).

The Courier Supply: How many delivery partners are logged in (total_onshift_partners), how many are actively driving an order (total_busy_partners), and how many orders are sitting in the backlog queue waiting for a driver (total_outstanding_orders).

 How the Data Was Cleaned & Prepped
Before jumping straight into making charts, a bit of housekeeping had to happen on the Base Data sheet to keep our calculations accurate:

Filling in the Blanks: Thousands of restaurants didn't have a cuisine type attached. Instead of throwing these rows away, they were labeled "Unknown" so we didn't lose track of their order volume.

Protecting the Averages: For rows missing driver metrics, the cells were intentionally left blank. If we forced a 0 into those spots, Excel would think there were literally zero drivers available, which would completely ruin our average calculations later.

Filtering Incomplete Trips: Exactly 7 orders never logged a final delivery time. Because you can't measure a trip that never ended, these 7 rows were filtered out to avoid breaking our time formulas.

 The Custom Columns Added:
delivery_duration: Measures the total trip time in minutes: =(actual_delivery_time - created_at) * 1440

order_hour: Extracts just the hour of the day so we can map out a 24-hour timeline.

day_of_week: Converts dates into numbers 1 through 7 so we can see weekly patterns.

under_30_flag: A quick Yes/No marker (1 or 0) tracking if a delivery made it under the 30-minute mark.

 The Big Takeaways & Insights
 Sheet 2: The Basics
The Midnight Rush: The data shows a massive demand wave peaking between Midnight and 3:00 AM UTC. Because of the timezone differences, this actually maps to the heavy evening dinner rush in the US!

Weekly Rhythm: By tracking order counts by the day of the week, we can visually see exactly which days demand hits a valley and when the weekend rush begins.

Cart Sizes: We ran a correlation test between how many items people buy and their final bill. This shows the business exactly how predictable our revenue growth is based on basket sizes.

 Sheet 3: The Logistics Deep-Dive
The Courier Bottleneck: The data proves a clear rule: when driver availability drops low during peak hours, delivery times instantly spike. More drivers online directly equals faster, happier customers.

Finding the Chaos Zones: By tracking the standard deviation of delivery times across different regions, we can highlight which specific markets are highly unpredictable and need better operational control.

Premium Targets: By filtering out orders that cost more than the baseline platform average, we mapped out the exact food categories that bring in the most money. These are the prime targets for future premium advertising campaigns!

 Software & Features Used
Platform: Microsoft Excel

Core Toolkit: Dynamic Excel Tables, Datetime Conversions, Pivot Tables, Statistical Histograms, Time-series Line Charts, Correlation Analysis (=CORREL), and logical tracking formulas (IF, VALUE, HOUR, WEEKDAY).