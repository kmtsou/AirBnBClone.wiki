Welcome to the CloneBnb wiki!

Database diagram:
![airbnb_dbdiagram](https://user-images.githubusercontent.com/101781631/185717260-fc14d566-4423-4780-ad08-bf2ec03c6cd4.png)




Feature list:
spots
reviews
bookings

redux state pseudocode:
```json
{
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        }
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        }
    }
}
}
```