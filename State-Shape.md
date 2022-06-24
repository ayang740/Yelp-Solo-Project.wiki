store = {
    session: {},
    pizzeriaDetail: {
        pizzeriaId: {
                pizzeriaData,
                user: {userData for business owner},
                reviews: {
                    reviewId: {
                            reviewData,
                            user: {userData of author}
                    },
                    optionalOrderedList: []
                }
        }
    },
    allPizzaerias: {
        pizzeriaId: {
            pizzaeriaData,
            user: {userData for business owner}
        },
        optionalOrderedList: []
    }
}