# Sample State

```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Robert",
                email: "coffeelover@aol.com"
            },
            2: {
                id: 2,
                username: "Stephanie",
                email: "swiftgurl@hotmail.com"
            },
            3: {
                id: 3,
                username: "Greg",
                email: "123@456.com"
            }
        },
        listings: {
            1: {
                id: 1,
                heading: "Rustic Yet Luxurious Cabin in the Redwoods",
                user_id: 2,
                location: "Occidental, California, United States"
            },
            2: {
                id: 2,
                heading: "The Cobb Haus",
                user_id: 3,
                location: "Cobb, California, United States"
            },
            3: {
                id: 3,
                heading: "Carpe Diem a dream corner on a dream island",
                user_id: 1,
                location: "Martingana, Sicily, Italy"
            }
        },
        reservations: {
            10: {
                id: 10,
                user_id: 1,
                price_per_night: 110,
                check_in_date: "2023-05-10",
                check_out_date: "2023-05-13",
                num_guests: 2
            },
            12: {
                id: 12,
                user_id: 3,
                price_per_night: 540,
                check_in_date: "2023-04-25",
                check_out_date: "2023-04-26",
                num_guests: 2
            }
        },
        locations: {
            1: {
                id: 1,
                name: "Groveland, California, United States",
                description: "The house is in a peaceful gated community called Pine Mountain Lake. This community has standards and guidelines that keeps the neighborhood beautiful, safe, and friendly! I will happily provide the PMLA Guest and Renter Handbook upon request prior to booking if you'd like. There is also a copy in the house."
            },
            2: {
                id: 2,
                name: "Bass Lake, California, United States",
                description: ""
            }
        },
        reviews: {
            1: {
                id: 1,
                user_id: 5,
                date: "March 2022",
                body: "My friends and I visited Yosemite national park and Alaina’s home was the perfect location. I loved how it was not too far from the park. The home had clear instructions and was a very nice stay. I would highly recommend Alaina’s home!"
            },
            2: {
                id: 2,
                user_id: 6,
                date: "February 2023",
                body: "It’s a fantastic place. We really enjoyed the stay!"
            }
        }
    }
}
```





