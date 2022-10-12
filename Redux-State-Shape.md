```js
store = {
    session: {
        user: {
            id,
            username,
            email,
            firstName,
            lastName
        }
    },
    spots: {
        ...spotId: {
            spot,
            ownerId,
            address,
            city,
            state,
            country,
            lat,
            lng,
            name,
            description,
            price,
            createdAt,
            updatedAt,
            previewImage,
            avgRating
        }
    },
    reviews: {
        ...reviewId: {
            id,
            review,
            stars,
            userId,
            spotId,
            createdAt,
            updatedAt,
            User: {
                id,
                firstName,
                lastName
            }
        }
    },
}
```