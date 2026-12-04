# HOTEL BOOKING DATA CLEANING AND ANALYSIS

## 1. Introduction
This project focuses on cleaning, preprocessing, and analyzing the Hotel Booking dataset using Python. It helps understand reservation details, cancellation patterns, guest information, and booking trends.

## 2. Objectives
- To explore the Hotel Booking dataset.
- To identify and handle missing values.
- To remove duplicate records.
- To create new features.
- To analyze reservation and cancellation details.
- To detect outliers in the dataset.

## 3. Tools and Technologies Used
- **Programming Language:** Python
- **Platform:** Google Colab
- **Libraries:**
  - Pandas
  - NumPy

## 4. Dataset Description
The dataset contains hotel reservation information, including:
- Hotel
- Is Cancelled
- Lead Time
- Country
- Agent
- Company
- Adults
- Children
- Babies
- Weekend Nights
- Week Nights
- ADR

## 5. Data Exploration
- Displayed the first five records.
- Displayed the last five records.
- Checked dataset shape.
- Examined data types.
- Generated statistical summaries.
- Analyzed reservation status and repeated guests.

## 6. Data Cleaning
- Replaced missing country values with "Unknown".
- Replaced missing agent values with 0.
- Replaced missing company values with 0.
- Removed duplicate records.
- Checked remaining missing values.

## 7. Feature Engineering

### 7.1 Total Stay Duration
Created a new column called `total_stay_duration`.

Formula:

Total Stay Duration = Weekend Nights + Week Nights

### 7.2 Total Guests
Created a new column called `total_guests`.

Formula:

Total Guests = Adults + Children + Babies

## 8. Reservation Analytics
- Calculated total reservations.
- Identified cancelled reservations.
- Identified non-cancelled reservations.
- Calculated cancellation percentage.
- Analyzed cancellation rates by hotel.
- Calculated average lead time for each hotel.

## 9. Outlier Detection
Used the Interquartile Range (IQR) method to detect outliers in:
- Lead Time
- ADR (Average Daily Rate)

Calculated Q1, Q3, IQR, lower bounds, and upper bounds.

## 10. Output
The cleaned dataset is saved as:

`cleaned_hotel_bookings.csv`

## 11. Conclusion
The Hotel Booking dataset was successfully explored, cleaned, and analyzed using Python. Missing values were handled, duplicate records were removed, new features were created, reservation analytics were performed, and outliers were identified. The cleaned dataset is ready for further analysis.
