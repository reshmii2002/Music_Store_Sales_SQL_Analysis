# Music Store SQL Analysis

A data analysis project built with **PostgreSQL** to explore a digital music store database and answer business questions related to sales, customers, artists, tracks, and playlists.

## Database Schema
![Music Database Schema](Music_Database_Schema.png)

## Business Questions Answered

### Question Set 1 – Easy
1. Who is the senior-most employee based on job title?
2. Which countries have the most invoices?
3. What are the top 3 values of total invoice?
4. Which city has the best customers? We would like to throw a promotional Music Festival in the city we made the most money. Write a query that returns one city that has the highest sum of invoice totals. Return both the city name & sum of all invoice totals.
5. Who is the best customer? The customer who has spent the most money will be declared the best customer. Write a query that returns the person who has spent the most money.

### Question Set 2 – Moderate
1. Write a query to return the email, first name, last name, & genre of all Rock Music listeners. Return your list ordered alphabetically by email starting with A.
2. Let's invite the artists who have written the most rock music in our dataset. Write a query that returns the artist name and total track count of the top 10 rock bands.
3. Return all the track names that have a song length longer than the average song length. Return the Name and Milliseconds for each track. Order by the song length with the longest songs listed first.

### Question Set 3 – Advanced
1. Find how much amount is spent by each customer on artists. Write a query to return customer name, artist name, and total spent.
2. We want to find out the most popular music genre for each country. We determine the most popular genre as the genre with the highest amount of purchases. Write a query that returns each country along with the top genre. For countries where the maximum number of purchases is shared, return all genres.
3. Write a query that determines the customer that has spent the most on music for each country. Write a query that returns the country along with the top customer and how much they spent. For countries where the top amount spent is shared, provide all customers who spent this amount.

## Tools Used
* **PostgreSQL** (Database & SQL Queries)
* **pgAdmin** (Database Management & Restoration)

## Files Included
* **`Music_Store_database.sql`** – PostgreSQL binary backup file (`PGDMP` format, PostgreSQL 14.5) containing the `music_database` schema and data.
* **`music_store_data_analysis.sql`** – SQL queries written to analyze the database and answer the questions above.
* **`Music_Database_Schema.png`** – Database schema diagram.

## Database Overview
The database consists of **11 tables**:
`album`, `artist`, `customer`, `employee`, `genre`, `invoice`, `invoice_line`, `media_type`, `playlist`, `playlist_track`, and `track`.

## How to Set Up and Run the Project

> **Note:** `Music_Store_database.sql` is a PostgreSQL binary backup, not a plain-text SQL script. Do not run it directly inside the Query Tool—restore it using pgAdmin instead.

1. Open **pgAdmin** and create a new empty database (for example, `music_database`).
2. Right-click the newly created database and select **Restore...**.
3. Choose `Music_Store_database.sql` as the filename and click **Restore**.
4. Once the restore finishes, refresh the database to confirm that all 11 tables are loaded.
5. Open **`music_store_data_analysis.sql`** in the **Query Tool** connected to that database to explore and run the analysis queries.
