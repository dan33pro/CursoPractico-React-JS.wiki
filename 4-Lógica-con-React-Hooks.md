## Lógica con React Hooks

### React useState and Toggle menú

Vamos a usar `Hooks` para agregar o quitar los menus de mobilie 
o dexktop, para esto en nuestro componente `header` agreagamos
estos `import`

    ```jsx
    import MenuDesktop from '@components/MenuDesktop';
    import MenuMobilie from '@components/MenuMobile';
    ```

1. Agregamos los dos `Hooks` dentro de nuestros `componentes`

    ```jsx
    const [toggleD, setToggleD] = useState(false);
    const handleToggleD = () => {
        setToggleD(!toggleD);
        setToggleM(false);
    };

    const [toggleM, setToggleM] = useState(false);
    const handleToggleM = () => {
        setToggleM(!toggleM);
        setToggleD(false);
    };
    ```
 2. Añadimos el atrobito `onClick` segun necesitemos

    ```jsx
    onClick={handleToggleM}
    onClick={handleToggleD}
    ```

### useEffect y consumo de APIs

UseEffect es una manera de que nuestro componente de React, puede recibir nueva info, re-renderizar o cambiar su contenido, cuando una función se haya completado. Es decir, podemos controlar el momento en el cual nuestro componente tome un cierto comportamiento.

1. Instalamos las dependencias

    ```npm
    npm install axios
    npm install @babel/plugin-transform-runtime
    ```

2. Agregamos la configuración para nuestro plugin de `babel` en el archivo `.babelrc`

    ```json
    {
        "presets": [
            "@babel/preset-env",
            "@babel/preset-react"
        ],
        "plugins": [
            "@babel/plugin-transform-runtime"
        ]
    }
    ```

3. En nuestro contenedor `ProductList.jsx` vamos a agregar temporalmente

    ```jsx
    const API = 'https://api.escuelajs.co/api/v1/products';
    ```

    También importamos

    ```jsx
    import React, { useEffect, useState } from 'react';
    import axios from 'axios';
    ```

    Ahora agregamos nuestro `Hook` y usamos `useEffect`

    ```jsx
    const [products, setProducts] = useState([]);
    useEffect(async () => {
        const response = await axios(API);
        setProducts(response.data);
    }, []);
    ```

    Con esto traemos la lista de productos haciendo la petición a nuestra `API`
    a través de `axios` y con asinacronismo esperamos la respuesta antes de
    agregar los productos a nuestro array de `products` del `Hook`.

### Custom Hooks para la tienda

1. Ahora vamos a crear un folder `hooks` dentro de `src` agreamos el alias en los
archivos de configuración de `webpack` y ahora vamos a pasar el `Hook` que 
creamos temporalmente dentro de `ProductList.jsx` y lo agregamos a un
archivo dentro de `src/hooks/useGetProducts.js`

    ```js
    import { useEffect, useState } from "react";
    import axios from "axios";

    const useGetProducts = (API) => {
        const [products, setProducts] = useState([]);

        useEffect(async () => {
            const response = await axios(API);
            setProducts(response.data);
        }, []);

        return products;
    };

    export default useGetProducts;
    ```

2. Ahora podemos usar nuestro `custom hook` siempre que necesitemos, por ultimo
en el archivo `ProductList.jsx` ya podemos quitar el import de `axios`, `useEffect` y
`useState`, en su lugar importamos

    ```jsx
    import useGetProducts from '@hooks/useGetProducts';
    ```

Y nuestro componente quedaría así

    ```jsx
    import React from 'react';
    import ProductItem from '@components/ProductItem';
    import useGetProducts from '@hooks/useGetProducts';
    import '@styles/ProductList.scss';

    const API = 'https://api.escuelajs.co/api/v1/products';

    const ProductList = () => {
    const products = useGetProducts(API);

    return (
        <section className="ProductList">
        <div className="ProductList-container">
            {products.map(product => (
            <ProductItem product = {product} key = {product.id}/>
            ))}
        </div>
        </section>
    );
    }

    export default ProductList;
    ```

3. Como vemos hacemos uso de nuestro `custom hook` y nuestro `ProductItem`
ahora recibe dos parametros un `product` y un `key` para que podemos
identificar cada producto con un `id` en nuestro `virtualDom`.

4. En nuestro componente `ProductItem.jsx` decimos que va a 
recibir el parametro `product`

    ```jsx
    const ProductItem = ({product}) => {
    ...
    }
    ```

5. Y remplazamos la información que necesitemos en la estructura de
nuestro componenete

    ```jsx
    return (
        <div className ="ProductItem">
            <img src={product.images[0]} alt={product.title} />
            <div className ="ProductItem-info">
                <div>
                    <p>${product.price}</p>
                    <p>{product.title}</p>
                </div>
                <figure onClick={handleClick}>
                    <img src={btAddCart} alt="" />
                </figure>
            </div>
        </div>
    );
    ```

### useRef y formularios

Cuando queremos enviar información desde nuestros dormularios hasta nuestro
Back End podemos usar `useState` sin embargo no es la mejor froma de hacerlo
en su lugar podemos usar `useRef`, para esto en nuestro `Login.jsx` importamos

    ```jsx
    import React, { useRef } from 'react';
    ```

1. Vamos a implementar nuestro `hook` de la siguinete manera

    ```jsx
    const form = useRef(null);

    const handleSubmit = () => {
        const formData = new FormData(form.current);
        const data = {
        username: formData.get('email'),
        password: formData.get('password'),
        };
        console.log(data);
    }
    ```

2. Donde nuestro formulario tendría la siguinete estructura

    ```jsx
    <form action="/" className ="form" ref={form}>
        <label htmlFor="email" className ="label">Email address</label>
        <input type="text" name="email" placeholder="name@example.com" className ="input input-email" />
        <label htmlFor="plassword" className ="label">Password</label>
        <input type="password" name="password" placeholder="*********" className ="input input-password" />
        <button onClick={handleSubmit} className ="primary-button login-button">
        Log in
        </ button>
        <a href="/">Forgot my password</a>
    </form>
    ```

Nuetro `form` una referencia a nuestra constante `form`, y cada `input`
una propiedad `name` que es la que usamos para obtener su valor con
`formData.getData('name')`

3. Para cambiar el comportamiento por default de nuestro `form` tenemos que
hacer un `preventDefault`.

    ```jsx
    const handleSubmit = (event) => {
    event.preventDefault();
    const formData = new FormData(form.current);
    const data = {
        username: formData.get('email'),
        password: formData.get('password'),
    };
    console.log(data);
    }
    ```

### React Context

Es una solución para manejar un contexto global en nuestra aplicación, 
con esto por ejemplo no tendriamos que pasar los `props` por todos
los padres de un componenete hasta llegar al hijo que necesitemos.

1. Creamos una carpeta `context` en `src` con un archivo `AppContext`.

    ```js
    import React from 'react';

    const AppContext = React.createContext({});

    export default AppContext;
    ```

2. Agregamos el alias de `context` en los archivos de configuración de `webpack`.

3. Creamos un nuevo `custom hook` para el estado inicial de muestro `context`, con
el nombre `useInitialState.js`

    ```js
    import { useState } from "react";

    const initialState = {
        cart: [],
    };

    const useInitialState = () => {
        const [state, setState] = useState(initialState);

        const addToCart = (payload) => {
            setState({
                ...state,
                cart: [
                    ...state.cart,
                    payload,
                ]
            })
        }

        return {
            state,
            addToCart,
        };
    };

    export default useInitialState;
    ```

4. Con esto en nuestro archivo `App.jsx` imortamos

    ```jsx
    import AppContext from '@context/AppContext';
    import useInitialState from '@hooks/useInitialState';
    ```
    Cremos una constante con el estado inical y en el return agregamos el contexto
    con su estado inicial.

    ```jsx
    const App = () => {
        const initialState = useInitialState();
        
        return (
            <AppContext.Provider value={initialState}>
                <BrowserRouter>
                    ...
                </BrowserRouter>
            </AppContext.Provider>
        );
    }
    ```

### Completando el carrito de compras

1. Para que en nuestro carrito incremente el numero cada vez que
damos click en el boton para agregar un producto, vamos a importar
en el `Header.jsx`

    ```jsx
    import React, { useState, useContext } from 'react';
    import AppContext from '@context/AppContext';
    ```

2. Agregamos la variable del estado

    ```jsx
    const Header = () => {
        const { state } = useContext(AppContext);
        ...
    }
    ```

### Orden de compra

Ahora en nuestra orden de compra tenemos que agregar cada producto 
que vamos agregando, para esto usamos tambien el contexto

1. Imprtamos lo necesario

    ```jsx
    import React, { useContext } from 'react';
    import AppContext from '@context/AppContext';
    ```

2. Agregamos la constante para el estado

    ```jsx
    const MyOrder = () => {
        const { state } = useContext(AppContext);
        ...
    }
    ```

3. Donde necesitamos agregar los `OrderItem`, agregamos un `.map()` por
cada elemento del `cart` en el `state` de la app.

    ```jsx
    ...
    <div className="MyOrder-content">
        {state.cart.map(product => (
            <OrderItem product={product} key={`orderItem-${product.id}`} />
        ))}
        <div className="order">
            ...
        </div>
    </div>
    ```

4. Ya añadiendo nuestros componentes vamos a ajustarlos, en el `OrderItem.jsx`
ahora recibimos un `product` con el que vamos a remplazar la información
necesaria para cada producto.

    ```jsx
    const OrderItem = ({ product }) => {
    return (
        <div className ="OrderItem">
            <figure>
                <img src={product.images[0]} alt={product.title} />
            </figure>
            <p>{product.title}</p>
            <p>${product.price}</p>
            <img src={iconClose} alt="close" className ="OrderItem-close" />
        </div>
    );
    }
    ```

### Calculando el precio total

En el archivo `MyOrder.jsx` vamos a agregar una función para calcular el
total de los elementos en el carrito de compras, función que de ser necesario
podriamos convertir en un `custom hook`.

    ```jsx
    const sumTotal = () => {
        const reducer = (accumulator, currentValue) => accumulator + currentValue.price;
        const sum = state.cart.reduce(reducer, 0);
        return sum;
    }
    ```

Remplazamos en la estructura `html` del archivo por el llamado
a esta función

    ```jsx
    ...
    <div className="order">
        <p>
            <span>Total</span>
        </p>
        <p>${sumTotal()}</p>
    </div>
    ```

### Eliminando productos del carrito

1. Para esto vamos a agregar una nueva función en nuestro `useInitialState`

    ```js
    ...
    const removeFromCart = (indexValue) => {
        setState({
            ...state,
            cart: state.cart.filter( (item, index) => index != indexValue ),
        })
    }

    return {
        state,
        addToCart,
        removeFromCart,
    };
    ```

2. En nuestro `OrderItem` vamos a importar

    ```jsx
    import React, {useContext} from 'react';
    import AppContext from '@context/AppContext';
    ```

3. Y agregamos la función de control y la constate del metodo
que necesitamos del estado

    ```jsx
    const OrderItem = (props) => {
        const { product, indexValue } = props;
        const { removeFromCart } = useContext(AppContext);

        const handleRemove = (index) => {
            removeFromCart(index);
        }
        ...
    ```

4. Agregamos el evento en el elemento activador

    ```jsx
    <img src={iconClose} alt="close" className ="OrderItem-close"  onClick={() => handleRemove(indexValue)}/>
    ```

5. Hacemos los cambios de `props` en `MyOrder.jsx`

    ```jsx
    <div className="MyOrder-content">
        {state.cart.map((product, index) => (
            <OrderItem indexValue={index} product={product} key={`orderItem-${product.id}`} />
        ))}
    </div>
    ```

### Optimización

1. Instalamos las dependecias de optimización

    ```npm
    npm install css-minimizer-webpack-plugin terser-webpack-plugin -D
    ```

2. Agregamos la configuración en nuestro archivo de configuració `webpack.config.js`.

    ```js
    const CssMinimizerPlugin = require('css-minimizer-webpack-plugin');
    const TerserWebpackPlugin = require('terser-webpack-plugin');
    ```

3. Agregamos la propiedad de `optization`

    ```js
    optimization: {
        minimize: true,
        minimizer: [
            new CssMinimizerPlugin(),
            new TerserWebpackPlugin(),
        ],
    },
    ```
