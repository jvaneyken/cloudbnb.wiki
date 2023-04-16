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
        }
    }
}
```





reservations

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
user_id | integer | not null, indexed, foreign key
price | integer | not null
check_in_date | string | not null
`check_out_date | string | not null
num_guests | integer | not null



