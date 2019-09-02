```js
{
    entities: {
        products: {
            32: {
                id: 32,
                title: 'wall decorative mesh grid',
                price: 19.20,
                description: 'A must have decorative item for your bedroom',
                categoryId: 2,
                shopId: 45
            }
        },
        users: {
            3: {
                id: 3,
                username: 'Winnie'
            }
        },
        shops: {
            45: {
                id: 45,
                name: 'The Wanderers',
                ownerId: 3
            }
        },
        reviews: {
            22: {
                id: 22,
                rating: 5,
                body: 'The product is awesome!',
                productId: 32,
                userId: 2
            }
        },
        favorites: {
            1: {
                id: 1,
                favoriteableType: 'products',
                favoriteableId: 32,
                user_id: 3
            }
        },
        categories: {
            2: {
                id: 2,
                name: 'House Decorations'
            }
        },
        cartItems: {
            44: {
                id: 44,
                productId: 32,
                quantity: 2
            }
        }
    },
    session: {
        currentUser: 24
    },
    errors: {
        session: ["Incorrect email/password combination"],
        user: [],
        cart: ["Your cart is empty"],
        review: []
    }
}