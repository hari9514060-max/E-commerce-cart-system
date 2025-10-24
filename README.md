# E-commerce-cart-system
from flask import Flask, render_template, redirect, url_for, request, session

app = Flask(__name__)
app.secret_key = 'secret123'  # use environment variable in production

# Mock product database
PRODUCTS = {
    1: {'name': 'Laptop', 'price': 800},
    2: {'name': 'Headphones', 'price': 150},
    3: {'name': 'Keyboard', 'price': 100},
    4: {'name': 'Mouse', 'price': 50},
}

@app.route('/')
def index():
    return render_template('index.html', products=PRODUCTS)

@app.route('/add/<int:product_id>')
def add_to_cart(product_id):
    if 'cart' not in session:
        session['cart'] = {}
    cart = session['cart']
    cart[str(product_id)] = cart.get(str(product_id), 0) + 1
    session['cart'] = cart
    return redirect(url_for('index'))

@app.route('/cart')
def cart():
    cart = session.get('cart', {})
    total = 0
    items = []

    for pid, qty in cart.items():
        product = PRODUCTS.get(int(pid))
        subtotal = product['price'] * qty
        total += subtotal
        items.append({'id': pid, 'name': product['name'], 'qty': qty, 'subtotal': subtotal})

    return render_template('cart.html', items=items, total=total)

@app.route('/remove/<int:product_id>')
def remove_from_cart(product_id):
    cart = session.get('cart', {})
    cart.pop(str(product_id), None)
    session['cart'] = cart
    return redirect(url_for('cart'))

@app.route('/clear')
def clear_cart():
    session.pop('cart', None)
    return redirect(url_for('index'))

if __name__ == '__main__':
    app.run(debug=True)
    
tamplates/index.html

<!DOCTYPE html>
<html lang="en">
<head>
    <title>Shop</title>
</head>
<body>
    <h1>🛍️ Product List</h1>
    <a href="{{ url_for('cart') }}">View Cart</a>
    <ul>
        {% for id, product in products.items() %}
        <li>
            <b>{{ product.name }}</b> - ${{ product.price }}
            <a href="{{ url_for('add_to_cart', product_id=id) }}">Add to Cart</a>
        </li>
        {% endfor %}
    </ul>
</body>
</html>

tamplates/cart.html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Your Cart</title>
</head>
<body>
    <h1>🛒 Shopping Cart</h1>
    <a href="{{ url_for('index') }}">Continue Shopping</a> |
    <a href="{{ url_for('clear_cart') }}">Clear Cart</a>

    {% if items %}
    <ul>
        {% for item in items %}
        <li>
            {{ item.name }} — Quantity: {{ item.qty }} — Subtotal: ${{ item.subtotal }}
            <a href="{{ url_for('remove_from_cart', product_id=item.id) }}">Remove</a>
        </li>
        {% endfor %}
    </ul>
    <h3>Total: ${{ total }}</h3>
    {% else %}
    <p>Your cart is empty!</p>
    {% endif %}
</body>
</html>
