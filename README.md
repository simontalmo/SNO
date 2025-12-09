kan du gjøre koden ferdig? 
# SNO Premium Ski Apparel - GitHub Prosjekt

## 📁 Prosjektstruktur

```
sno-ecommerce/
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── index.html
├── .gitignore
├── README.md
└── src/
    ├── main.jsx
    └── App.jsx
```

---

## 📄 package.json

```json
{
  "name": "sno-ecommerce",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "framer-motion": "^11.0.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.0",
    "autoprefixer": "^10.4.19",
    "postcss": "^8.4.38",
    "tailwindcss": "^3.4.3",
    "vite": "^5.2.0"
  }
}
```

---

## 📄 vite.config.js

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/'
})
```

---

## 📄 tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

---

## 📄 postcss.config.js

```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

---

## 📄 index.html

```html
<!doctype html>
<html lang="no">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="SNO - Premium Ski Apparel, Norwegian Excellence" />
    <title>SNO - Premium Ski Apparel</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

## 📄 src/main.jsx

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

---

## 📄 src/index.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

::-webkit-scrollbar {
  width: 10px;
}

::-webkit-scrollbar-track {
  background: #1a1a1a;
}

::-webkit-scrollbar-thumb {
  background: #4b5563;
  border-radius: 5px;
}

::-webkit-scrollbar-thumb:hover {
  background: #6b7280;
}
```

---

## 📄 src/App.jsx

```jsx
import React, { useState, useEffect, useRef } from 'react';
import { motion, AnimatePresence, useScroll, useTransform, useSpring, useMotionValue } from 'framer-motion';

// Product SVG Components
const TShirtSVG = ({ color }) => {
  const fills = { Svart: '#1a1a1a', Hvit: '#ffffff', Grå: '#9ca3af' };
  const fill = fills[color] || '#1a1a1a';
  const stroke = color === 'Hvit' ? '#e5e7eb' : '#374151';
  
  return (
    <svg viewBox="0 0 200 200" className="w-full h-full">
      <defs>
        <linearGradient id={`tshirt-${color}`} x1="0%" y1="0%" x2="0%" y2="100%">
          <stop offset="0%" style={{ stopColor: fill, stopOpacity: 1 }} />
          <stop offset="100%" style={{ stopColor: fill, stopOpacity: 0.8 }} />
        </linearGradient>
      </defs>
      <path d="M60 40 L75 60 L75 130 Q75 140 85 140 L115 140 Q125 140 125 130 L125 60 L140 40 L155 50 L155 80 L145 90 L145 160 Q145 170 135 170 L65 170 Q55 170 55 160 L55 90 L45 80 L45 50 Z" 
            fill={`url(#tshirt-${color})`} stroke={stroke} strokeWidth="2"/>
      <text x="100" y="110" textAnchor="middle" fill={color === 'Hvit' ? '#1a1a1a' : '#ffffff'} fontSize="24" fontWeight="bold">🏔️</text>
    </svg>
  );
};

const HoodieSVG = ({ color }) => {
  const fills = { Svart: '#1a1a1a', Hvit: '#ffffff', Grå: '#9ca3af' };
  const fill = fills[color] || '#1a1a1a';
  const stroke = color === 'Hvit' ? '#e5e7eb' : '#374151';
  
  return (
    <svg viewBox="0 0 200 200" className="w-full h-full">
      <defs>
        <linearGradient id={`hoodie-${color}`} x1="0%" y1="0%" x2="0%" y2="100%">
          <stop offset="0%" style={{ stopColor: fill, stopOpacity: 1 }} />
          <stop offset="100%" style={{ stopColor: fill, stopOpacity: 0.7 }} />
        </linearGradient>
      </defs>
      <path d="M60 35 L75 55 L75 125 Q75 145 85 145 L115 145 Q125 145 125 125 L125 55 L140 35 L160 45 L160 85 L150 95 L150 170 Q150 180 140 180 L60 180 Q50 180 50 170 L50 95 L40 85 L40 45 Z" 
            fill={`url(#hoodie-${color})`} stroke={stroke} strokeWidth="2"/>
      <ellipse cx="100" cy="60" rx="15" ry="20" fill={`url(#hoodie-${color})`} stroke={stroke} strokeWidth="2"/>
      <path d="M85 75 Q85 85 100 90 Q115 85 115 75" fill="none" stroke={stroke} strokeWidth="2"/>
      <text x="100" y="125" textAnchor="middle" fill={color === 'Hvit' ? '#1a1a1a' : '#ffffff'} fontSize="20" fontWeight="bold">SNO</text>
    </svg>
  );
};

const BuffSVG = ({ color }) => {
  const fills = { Svart: '#1a1a1a', Hvit: '#ffffff', Grå: '#9ca3af' };
  const fill = fills[color] || '#1a1a1a';
  
  return (
    <svg viewBox="0 0 200 200" className="w-full h-full">
      <defs>
        <linearGradient id={`buff-${color}`} x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style={{ stopColor: fill, stopOpacity: 1 }} />
          <stop offset="100%" style={{ stopColor: fill, stopOpacity: 0.8 }} />
        </linearGradient>
      </defs>
      <ellipse cx="100" cy="100" rx="60" ry="50" fill={`url(#buff-${color})`} opacity="0.9"/>
      <ellipse cx="100" cy="100" rx="55" ry="45" fill={`url(#buff-${color})`}/>
      <text x="100" y="108" textAnchor="middle" fill={color === 'Hvit' ? '#1a1a1a' : '#ffffff'} fontSize="28" fontWeight="bold">🏔️</text>
    </svg>
  );
};

const GogglesSVG = () => {
  return (
    <svg viewBox="0 0 200 200" className="w-full h-full">
      <defs>
        <linearGradient id="goggles-frame" x1="0%" y1="0%" x2="0%" y2="100%">
          <stop offset="0%" style={{ stopColor: '#1a1a1a', stopOpacity: 1 }} />
          <stop offset="100%" style={{ stopColor: '#000000', stopOpacity: 1 }} />
        </linearGradient>
        <linearGradient id="goggles-lens" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style={{ stopColor: '#3b82f6', stopOpacity: 0.6 }} />
          <stop offset="100%" style={{ stopColor: '#8b5cf6', stopOpacity: 0.8 }} />
        </linearGradient>
      </defs>
      <ellipse cx="70" cy="100" rx="35" ry="30" fill="url(#goggles-lens)"/>
      <ellipse cx="130" cy="100" rx="35" ry="30" fill="url(#goggles-lens)"/>
      <path d="M35 100 Q30 100 25 95 L20 90 M165 100 Q170 100 175 95 L180 90" stroke="url(#goggles-frame)" strokeWidth="4" fill="none"/>
      <rect x="98" y="95" width="4" height="10" fill="url(#goggles-frame)"/>
      <ellipse cx="70" cy="100" rx="38" ry="33" fill="none" stroke="url(#goggles-frame)" strokeWidth="5"/>
      <ellipse cx="130" cy="100" rx="38" ry="33" fill="none" stroke="url(#goggles-frame)" strokeWidth="5"/>
    </svg>
  );
};

// Products Data
const products = [
  {
    id: 1,
    name: 'SNO T-skjorte',
    price: 399,
    description: 'Premium bomulls t-skjorte med eksklusivt fjellgrafisk design. Perfekt for både alpint og urbant bruk.',
    sizes: ['XS', 'S', 'M', 'L', 'XL', 'XXL', 'XXXL'],
    colors: ['Svart', 'Hvit', 'Grå'],
    component: TShirtSVG,
    category: 'Klær'
  },
  {
    id: 2,
    name: 'SNO Hettegenser',
    price: 1399,
    description: 'Tykk og luksuriøs hettegenser i premium kvalitet. Perfekt for après-ski og kalde vinterdager.',
    sizes: ['XS', 'S', 'M', 'L', 'XL', 'XXL', 'XXXL'],
    colors: ['Svart', 'Hvit', 'Grå'],
    component: HoodieSVG,
    category: 'Klær'
  },
  {
    id: 3,
    name: 'SNO Buff',
    price: 249,
    description: 'Multifunksjonell halsvarmere i mykt, pustende materiale. Holder deg varm på fjellet.',
    sizes: ['One-size'],
    colors: ['Svart', 'Hvit', 'Grå'],
    component: BuffSVG,
    category: 'Tilbehør'
  },
  {
    id: 4,
    name: 'SNO Skibriller',
    price: 1899,
    description: 'Premium skibriller med UV-beskyttelse og anti-dugg teknologi. Norsk design møter høyteknologi.',
    sizes: ['One-size'],
    colors: ['Svart'],
    component: GogglesSVG,
    category: 'Utstyr'
  }
];

const App = () => {
  const [cart, setCart] = useState([]);
  const [isCartOpen, setIsCartOpen] = useState(false);
  const [selectedProduct, setSelectedProduct] = useState(null);
  const [checkoutStep, setCheckoutStep] = useState(0);
  const [showSnow, setShowSnow] = useState(false);
  const [searchQuery, setSearchQuery] = useState('');
  const [selectedCategory, setSelectedCategory] = useState('Alle');
  const [notification, setNotification] = useState(null);
  const [orderComplete, setOrderComplete] = useState(false);
  const [formData, setFormData] = useState({
    name: '', email: '', address: '', city: '', zip: ''
  });
  
  const { scrollYProgress } = useScroll();
  const heroRef = useRef(null);

  // Add to cart
  const addToCart = (product, size, color) => {
    const cartItem = {
      ...product,
      selectedSize: size,
      selectedColor: color,
      quantity: 1,
      cartId: Date.now()
    };
    setCart([...cart, cartItem]);
    showNotification(`${product.name} lagt til i handlekurven!`);
  };

  // Update quantity
  const updateQuantity = (cartId, delta) => {
    setCart(cart.map(item => 
      item.cartId === cartId 
        ? { ...item, quantity: Math.max(1, item.quantity + delta) }
        : item
    ));
  };

  // Remove from cart
  const removeFromCart = (cartId) => {
    setCart(cart.filter(item => item.cartId !== cartId));
    showNotification('Vare fjernet fra handlekurven');
  };

  // Calculate totals
  const subtotal = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
  const shipping = subtotal >= 1400 ? 0 : 99;
  const total = subtotal + shipping;

  // Show notification
  const showNotification = (message) => {
    setNotification(message);
    setTimeout(() => setNotification(null), 3000);
  };

  // Complete order
  const completeOrder = () => {
    setOrderComplete(true);
    setTimeout(() => {
      setOrderComplete(false);
      setCheckoutStep(0);
      setCart([]);
      setIsCartOpen(false);
    }, 5000);
  };

  // Filtered products
  const filteredProducts = products.filter(p => {
    const matchesSearch = p.name.toLowerCase().includes(searchQuery.toLowerCase());
    const matchesCategory = selectedCategory === 'Alle' || p.category === selectedCategory;
    return matchesSearch && matchesCategory;
  });

  return (
    <div className="bg-black text-white min-h-screen overflow-x-hidden">
      {/* Progress Bar */}
      <motion.div
        className="fixed top-0 left-0 right-0 h-1 bg-gradient-to-r from-blue-500 to-purple-500 origin-left z-50"
        style={{ scaleX: scrollYProgress }}
      />

      {/* Snow Effect */}
      <AnimatePresence>
        {showSnow && (
          <div className="fixed inset-0 pointer-events-none z-40">
            {[...Array(50)].map((_, i) => (
              <motion.div
                key={i}
                className="absolute w-2 h-2 bg-white rounded-full opacity-70"
                initial={{ x: Math.random() * (typeof window !== 'undefined' ? window.innerWidth : 1000), y: -20 }}
                animate={{
                  y: (typeof window !== 'undefined' ? window.innerHeight : 800) + 20,
                  x: Math.random() * (typeof window !== 'undefined' ? window.innerWidth : 1000),
                }}
                transition={{
                  duration: Math.random() * 5 + 5,
                  repeat: Infinity,
                  ease: 'linear'
                }}
              />
            ))}
          </div>
        )}
      </AnimatePresence>

      {/* Notification Toast */}
      <AnimatePresence>
        {notification && (
          <motion.div
            initial={{ x: 400, opacity: 0 }}
            animate={{ x: 0, opacity: 1 }}
            exit={{ x: 400, opacity: 0 }}
            className="fixed top-20 right-4 bg-white text-black px-6 py-4 rounded-lg shadow-2xl z-50"
          >
            <p className="font-semibold">{notification}</p>
          </motion.div>
        )}
      </AnimatePresence>

      {/* Header */}
      <motion.header
        className="fixed top-0 left-0 right-0 z-40 transition-all duration-300"
        initial={{ backgroundColor: 'rgba(0,0,0,0)' }}
        animate={{
          backgroundColor: scrollYProgress.get() > 0.1 ? 'rgba(0,0,0,0.8)' : 'rgba(0,0,0,0)',
          backdropFilter: scrollYProgress.get() > 0.1 ? 'blur(10px)' : 'blur(0px)'
        }}
      >
        <div className="max-w-7xl mx-auto px-4 py-4 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <span className="text-3xl">🏔️</span>
            <h1 className="text-2xl font-bold">SNO</h1>
          </div>
          
          <div className="flex items-center gap-6">
            <button
              onClick={() => setShowSnow(!showSnow)}
              className="text-sm hover:text-gray-300 transition-colors"
            >
              {showSnow ? '❄️ På' : '❄️ Av'}
            </button>
            
            <motion.button
              whileHover={{ scale: 1.05 }}
              whileTap={{ scale: 0.95 }}
              onClick={() => setIsCartOpen(true)}
              className="relative"
            >
              <span className="text-2xl">🛒</span>
              {cart.length > 0 && (
                <motion.span
                  initial={{ scale: 0 }}
                  animate={{ scale: 1 }}
                  className="absolute -top-2 -right-2 bg-blue-500 text-white text-xs w-5 h-5 rounded-full flex items-center justify-center font-bold"
                >
                  {cart.length}
                </motion.span>
              )}
            </motion.button>
          </div>
        </div>
      </motion.header>

      {/* Hero Section */}
      <section ref={heroRef} className="relative h-screen flex items-center justify-center overflow-hidden">
        <div className="absolute inset-0 bg-gradient-to-b from-black via-gray-900 to-black opacity-90" />
        
        <motion.div
          className="relative z-10 text-center px-4"
          initial={{ opacity: 0, y: 50 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1, delay: 0.2 }}
        >
          <motion.h2
            className="text-6xl md:text-8xl font-bold mb-4"
            initial={{ opacity: 0, y: 30 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.8, delay: 0.4 }}
          >
            Vinter 2025
          </motion.h2>
          
          <motion.h3
            className="text-6xl md:text-8xl font-bold mb-6 bg-gradient-to-r from-blue-400 to-purple-500 bg-clip-text text-transparent"
            initial={{ opacity: 0, y: 30 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.8, delay: 0.6 }}
          >
            Kolleksjon
          </motion.h3>
          
          <motion.p
            className="text-xl md:text-2xl text-gray-400 mb-8"
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            transition={{ duration: 0.8, delay: 0.8 }}
          >
            Limited Edition - Norsk Design
          </motion.p>
          
          <motion.button
            whileHover={{ scale: 1.05 }}
            whileTap={{ scale: 0.95 }}
            className="bg-white text-black px-8 py-4 rounded-full text-lg font-semibold hover:bg-gray-200 transition-colors"
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.8, delay: 1 }}
            onClick={() => document.getElementById('products')?.scrollIntoView({ behavior: 'smooth' })}
          >
            Utforsk Kolleksjonen
          </motion.button>
        </motion.div>
        
        <motion.div
          className="absolute bottom-10"
          animate={{ y: [0, 10, 0] }}
          transition={{ duration: 2, repeat: Infinity }}
        >
          <span className="text-4xl">↓</span>
        </motion.div>
      </section>

      {/* Products Section */}
      <section id="products" className="max-w-7xl mx-auto px-4 py-20">
        <motion.div
          initial={{ opacity: 0, y: 50 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{ duration: 0.8 }}
          className="mb-12"
        >
          <h3 className="text-5xl font-bold mb-6 text-center">Premium Kolleksjon</h3>
          
          {/* Filters */}
          <div className="flex flex-col md:flex-row gap-4 justify-center items-center mb-8">
            <input
              type="text"
              placeholder="Søk produkter..."
              value={searchQuery}
              onChange={(e) => setSearchQuery(e.target.value)}
              className="bg-gray-900 border border-gray-700 rounded-lg px-4 py-2 w-full md:w-64 focus:outline-none focus:border-blue-500 transition-colors"
            />
            
            <div className="flex gap-2">
              {['Alle', 'Klær', 'Tilbehør', 'Utstyr'].map(cat => (
                <button
                  key={cat}
                  onClick={() => setSelectedCategory(cat)}
                  className={`px-4 py-2 rounded-lg transition-colors ${
                    selectedCategory === cat
                      ? 'bg-white text-black'
                      : 'bg-gray-800 hover:bg-gray-700'
                  }`}
                >
                  {cat}
                </button>
              ))}
            </div>
          </div>
        </motion.div>

        {/* Product Grid */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          {filteredProducts.map((product, index) => (
            <motion.div
              key={product.id}
              initial={{ opacity: 0, y: 50 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ duration: 0.5, delay: index * 0.1 }}
              whileHover={{ y: -10 }}
              className="bg-gray-900 rounded-2xl overflow-hidden cursor-pointer group"
              onClick={() => setSelectedProduct(product)}
            >
              <div className="aspect-square p-8 bg-gradient-to-br from-gray-800 to-gray-900 relative overflow-hidden">
                <motion.div
                  whileHover={{ scale: 1.1, rotate: 5 }}
                  transition={{ duration: 0.3 }}
                  className="w-full h-full"
                >
                  <product.component color={product.colors[0]} />
                </motion.div>
              </div>
              
              <div className="p-6">
                <h4 className="text-xl font-bold mb-2">{product.name}</h4>
                <p className="text-gray-400 text-sm mb-4 line-clamp-2">{product.description}</p>
                <div className="flex justify-between items-center">
                  <span className="text-2xl font-bold">{product.price} NOK</span>
                  <motion.button
                    whileHover={{ scale: 1.1 }}
                    whileTap={{ scale: 0.9 }}
                    className="bg-white text-black px-4 py-2 rounded-lg font-semibold hover:bg-gray-200 transition-colors"
                  >
                    Se mer
                  </motion.button>
                </div>
              </div>
            </motion.div>
          ))}
        </div>
      </section>

      {/* Product Detail Modal */}
      <AnimatePresence>
        {selectedProduct && (
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            className="fixed inset-0 bg-black bg-opacity-90 z-50 flex items-center justify-center p-4"
            onClick={() => setSelectedProduct(null)}
          >
            <motion.div
              initial={{ scale: 0.9, opacity: 0 }}
              animate={{ scale: 1, opacity: 1 }}
              exit={{ scale: 0.9, opacity: 0 }}
              className="bg-gray-900 rounded-2xl max-w-4xl w-full max-h-[90vh] overflow-y-auto"
              onClick={(e) => e.stopPropagation()}
            >
              <div className="p-8">
                <div className="flex justify-between items-start mb-6">
                  <h3 className="text-4xl font-bold">{selectedProduct.name}</h3>
                  <button
                    onClick={() => setSelectedProduct(null)}
                    className="text-3xl hover:text-gray-400 transition-colors"
                  >
                    ×
                  </button>
                </div>
                
                <div className="grid md:grid-cols-2 gap-8">
                  <div className="aspect-square bg-gradient-to-br from-gray-800 to-black rounded-xl p-12">
                    <selectedProduct.component color={selectedProduct.colors[0]} />
                  </div>
                  
                  <div>
                    <p className="text-xl text-gray-300 mb-6">{selectedProduct.description}</p>
                    <p className="text-4xl font-bold mb-6">{selectedProduct.price} NOK</p>
                    
                    <div className="mb-6">
                      <p className="font-semibold mb-3">Velg størrelse:</p>
                      <div className="flex flex-wrap gap-2">
                        {selectedProduct.sizes.map(size => (
                          <button
                            key={size}
                            className="px-4 py-2 bg-gray-800 hover:bg-white hover:text-black rounded-lg transition-colors"
                          >
                            {size}
                          </button>
                        ))}
                      </div>
                    </div>
                    
                    <div className="mb-8">
                      <p className="font-semibold mb-3">Velg farge:</p>
                      <div className="flex gap-2">
                        {selectedProduct.colors.map(color => (
                          <div
                            key={color}
                            className="w-12 h-12 rounded-full border-2 border-gray-600 hover:border-white transition-colors cursor-pointer"
                            style={{
                              backgroundColor: color === 'Svart' ? '#1a1a1a' : color === 'Hvit' ? '#ffffff' : '#9ca3af'
                            }}
                            title={color}
                          />
                        ))}
                      </div>
                    </div>
                    
                    <motion.button
                      whileHover={{ scale: 1.05 }}
                      whileTap={{ scale: 0.95 }}
                      onClick={() => {
                        addToCart(selectedProduct, selectedProduct.sizes[0], selectedProduct.colors[0]);
                        setSelectedProduct(null);
                      }}
                      className="w-full bg-white text-black py-4 rounded-lg text-lg font-bold hover:bg-gray-200 transition-colors"
                    >
                      Legg til i handlekurv
                    </motion.button>
                  </div>
                </div>
              </div>
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>

      {/* Shopping Cart */}
      <AnimatePresence>
        {isCartOpen && (
          <>
            <motion.div
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              className="fixed inset-0 bg-black bg-opacity-50 z-50"
              onClick={() => setIsCartOpen(false)}
            />
            
            <motion.div
              initial={{ x: '100%' }}
              animate={{ x: 0 }}
              exit={{ x: '100%' }}
              transition={{ type: 'spring', damping: 25 }}
              className="fixed right-0 top-0 bottom-0 w-full md:w-[500px] bg-gray-900 z-50 overflow-y-auto"
            >
              {checkoutStep === 0 ? (
                <div className="p-6">
                  <div className="flex justify-between items-center mb-6">
                    <h3 className="text-2xl font-bold">Handlekurv</h3>
                    <button
                      onClick={() => setIsCartOpen(false)}
                      className="text-3xl hover:text-gray-400 transition-colors"
                    >
                      ×
                    </button>
                  </div>
                  
                  {cart.length === 0 ? (
                    <div className="text-center py-12">
                      <p className="text-4xl mb-4">🛒</p>
                      <p className="text-gray-400">Handlekurven er tom</p>
                    </div>
                  ) : (
                    <>
                      <div className="space-y-4 mb-6">
                        {cart.map(item => (
                          <motion.div
                            key={item.cartId}
                            layout
                            className="bg-gray-800 rounded-lg p-4 flex gap-4"
                          >
                            <div className="w-20 h-20 bg-gray-700 rounded-lg p-2">
                              <item.component color={item.selectedColor} />
                            </div>
                            
                            <div className="flex-1">
                              <h4 className="font-semibold">{item.name}</h4>
                              <p className="text-sm text-gray-400">{item.selectedSize} • {item.selectedColor}</p>
                              <p className="font-bold mt-1">{item.price} NOK</p>
                              
                              <div className="flex items-center gap-2 mt-2">
                                <button
                                  onClick={() => updateQuantity(item.cartId, -1)}
                                  className="w-6 h-6 bg-gray-700 rounded flex items-center justify-center hover:bg-gray-600"
                                >
                                  -
                                </button>
                                <span className="w-8 text-center">{item.quantity}</span>
                                <button
                                  onClick={() => updateQuantity(item.cartId, 1)}
                                  className="w-6 h-6 bg-gray-700 rounded flex items-center justify-center hover:bg-gray-600"
                                >
                                  +
                                </button>
                                <button
                                  onClick={() => removeFromCart(item.cartId)}
                                  className="ml-auto text-red-500 hover:text-red-400"
                                >
                                  Fjern
                                </button>
                              </div>
                            </div>
                          </motion.div>
                        ))}
                      </div>
                      
                      {subtotal < 1400 && (
                        <div className="mb-6 bg-blue-900 bg-opacity-30 border border-blue-500 rounded-lg p-4">
                          <p className="text-sm mb-2">
                            Legg til {1400 - subtotal} NOK for gratis frakt!
                          </p>
                          <div className="bg-gray-800 h-2 rounded-full overflow-hidden">
                            <div
                              className="bg-blue-500 h-full transition-all duration-300"
                              style={{ width: `${(subtotal / 1400) * 100}%` }}
                            />
                          </div>
                        </div>
                      )}
                      
                      <div className="border-t border-gray-700 pt-4 space-y-2">
                        <div className="flex justify-between">
                          <span>Delsum:</span>
                          <span className="font-semibold">{subtotal} NOK</span>
                        </div>
                        <div className="flex justify-between">
                          <span>Frakt:</span>
                          <span className="font-semibold">{shipping === 0 ? 'GRATIS' : `${shipping} NOK`}</span>
                        </div>
                        <div className="flex justify-between text-xl font-bold pt-2 border-t border-gray-700">
                          <span>Total:</span>
                          <span>{total} NOK</span>
                        </div>
                      </div>
                      
                      <motion.button
                        whileHover={{ scale: 1.02 }}
                        whileTap={{ scale: 0.98 }}
                        onClick={() => setCheckoutStep(1)}
                        className="w-full bg-white text-black py-4 rounded-lg font-bold mt-6 hover:bg-gray-200 transition-colors"
                      >
                        Gå til kassen
                      </motion.button>
                    </>
                  )}
                </div>
              ) : checkoutStep === 1 ? (
                <div className="p-6">
                  <div className="flex items-center mb-6">
                    <button
                      onClick={() => setCheckoutStep(0)}
                      className="text-2xl mr-4 hover:text-gray-400"
                    >
                      ←
                    </button>
                    <h3 className="text-2xl font-bold">Leveringsinfo</h3>
                  </div>
                  
                  <div className="space-y-4">
                    <input
                      type="text"
                      placeholder="Fullt navn"
                      value={formData.name}
                      onChange={(e) => setFormData({...formData, name: e.target.value})}
                      className="w-full bg-gray-800 border border-gray-700 rounded-lg px-4 py-3 focus:outline-none focus:border-blue-500"
                    />
                    <input
                      type="email"
                      placeholder="E-post"
                      value={formData.email}
                      onChange={(e) => setFormData({...formData, email: e.target.value})}
                      className="w-full bg-gray-800 border border-gray-700 rounded-lg px-4 py-3 focus:outline-none focus:border-blue-500"
                    />
                    <input
                      type="text"
                      placeholder="Adresse"
                      value={formData.address}
                      onChange={(e) => setFormData({...formData, address: e.target.value})}
                      className="w-full bg-gray-800 border border-gray-700 rounded-lg px-4 py-3 focus:outline-none focus:border-blue-500"
                    />
                    <div className="grid grid-cols-2 gap-4">
                      <input
                        type="text"
                        placeholder="By"
                        value={formData.city}
                        onChange={(e) => setFormData({...formData, city: e.target.value})}
                        className="w-full bg-gray-800 border border-gray-700 rounded-lg px-4 py-3 focus:outline-none focus:border-blue-500"
                      />
                      <input
                        type="text"
                        placeholder="Postnr"
                        value={formData.zip}
                        onChange={(e) => setFormData({...formData, zip: e.target.value})}
                        className="w-full bg-gray-800 border border-gray-700 rounded-lg px-4 py-3 focus:outline-none focus:border-blue-500"
                      />
                    </div>
                  </div>
                  
                  <motion.button
                    whileHover={{ scale: 1.02 }}
                    whileTap={{ scale: 0.98 }}
                    onClick={() => setCheckoutStep(2)}
                    className="w-full bg-white text-black py-4 rounded-lg font-bold mt-6"
                  >
                    Fortsett til betaling
                  </motion.button>
                </div>
              ) : (
                <div className="p-6">
                  <div className="flex items-center mb-6">
                    <button
                      onClick={() => setCheckoutStep(1)}
                      className="text-2xl mr-4 hover:text-gray-400"
                    >
                      ←
                    </button>
                    <h3 className="text-2xl font-bold">Betaling</h3>
                  </div>
                  
                  <p className="text-sm text-gray-400 mb-6 bg-blue-900 bg-opacity-20 p-4 rounded-lg">
                    Dette er en demo. For produksjon kreves Vipps eCom API og PayPal SDK integrasjon.
                  </p>
                  
                  <div className="space-y-4">
                    <motion.button
                      whileHover={{ scale: 1.02 }}
                      whileTap={{ scale: 0.98 }}
                      onClick={completeOrder}
                      className="w-full bg-orange-500 text-white py-4 rounded-lg font-bold flex items-center justify-center gap-2"
                    >
                      <span className="text-2xl">📱</span>
                      Betal med Vipps - {total} NOK
                    </motion.button>
                    
                    <motion.button
                      whileHover={{ scale: 1.02 }}
                      whileTap={{ scale: 0.98 }}
                      onClick={completeOrder}
                      className="w-full bg-blue-600 text-white py-4 rounded-lg font-bold flex items-center justify-center gap-2"
                    >
                      <span className="text-2xl">💳</span>
                      Betal med PayPal - {total} NOK
                    </motion.button>
                  </div>
                  
                  <div className="mt-6 pt-6 border-t border-gray-700">
                    <h4 className="font-semibold mb-4">Ordresammendrag</h4>
                    <div className="space-y-2 text-sm">
                      {cart.map(item => (
                        <div key={item.cartId} className="flex justify-between text-gray-400">
                          <span>{item.name} x{item.quantity}</span>
                          <span>{item.price * item.quantity} NOK</span>
                        </div>
                      ))}
                      <div className="flex justify-between pt-2 border-t border-gray-700 font-bold text-white">
                        <span>Total:</span>
                        <span>{total} NOK</span>
                      </div>
                    </div>
                  </div>
                </div>
              )}
            </motion.div>
          </>
        )}
      </AnimatePresence>

      {/* Order Complete Modal */}
      <AnimatePresence>
        {orderComplete && (
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            className="fixed inset-0 bg-black bg-opacity-90 z-[60] flex items-center justify-center p-4"
          >
            <motion.div
              initial={{ scale: 0.8, opacity: 0 }}
              animate={{ scale: 1, opacity: 1 }}
              exit={{ scale: 0.8, opacity: 0 }}
              className="bg-gradient-to-br from-gray-900 to-black rounded-2xl p-12 text-center max-w-md"
            >
              <motion.div
                initial={{ scale: 0 }}
                animate={{ scale: 1 }}
                transition={{ delay: 0.2, type: 'spring' }}
                className="text-6xl mb-6"
              >
                🎉
              </motion.div>
              
              <h3 className="text-3xl font-bold mb-4">Takk for din bestilling!</h3>
              <p className="text-gray-400 mb-6">
                Din ordre er mottatt og blir behandlet. Du vil motta en bekreftelse på e-post.
              </p>
              
              <div className="bg-gray-800 rounded-lg p-4 mb-6">
                <p className="text-sm text-gray-400 mb-2">Ordrenummer</p>
                <p className="font-mono font-bold text-lg">#SNO-{Date.now().toString().slice(-6)}</p>
              </div>
              
              <p className="text-sm text-gray-500">
                Leveringstid: 2-5 virkedager
              </p>
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>

      {/* Footer */}
      <footer className="bg-gray-900 mt-20 py-12">
        <div className="max-w-7xl mx-auto px-4">
          <div className="grid md:grid-cols-3 gap-8 mb-8">
            <div>
              <div className="flex items-center gap-2 mb-4">
                <span className="text-3xl">🏔️</span>
                <h3 className="text-2xl font-bold">SNO</h3>
              </div>
              <p className="text-gray-400">Premium Ski Apparel - Norwegian Excellence</p>
            </div>
            
            <div>
              <h4 className="font-bold mb-4">Kundeservice</h4>
              <ul className="space-y-2 text-gray-400">
                <li>30 dagers returrett</li>
                <li>Gratis frakt over 1.400 NOK</li>
                <li>Kontakt: post@sno.no</li>
                <li>Tlf: +47 123 45 678</li>
              </ul>
            </div>
            
            <div>
              <h4 className="font-bold mb-4">Nyhetsbrev</h4>
              <p className="text-gray-400 mb-4 text-sm">Få eksklusiv tilgang til nye produkter</p>
              <input
                type="email"
                placeholder="Din e-post"
                className="w-full bg-gray-800 border border-gray-700 rounded-lg px-4 py-2 mb-2"
              />
              <button className="w-full bg-white text-black py-2 rounded-lg font-semibold hover:bg-gray-200 transition-colors">
                Abonner
              </button>
            </div>
          </div>
          
          <div className="border-t border-gray-800 pt-8 text-center text-gray-500 text-sm">
            <p>© 2025 SNO. Alle rettigheter reservert. Made in Norway 🇳🇴</p>
          </div>
        </div>
      </footer>
    </div>
  );
};

export default App;
```

---

## 📄 .gitignore

```
# Dependencies
node_modules/

# Build output
dist/
build/

# Environment variables
.env
.env.local
.env.production

# Editor
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
npm-debug.log*
yarn-debug.log*
```

---

## 📄 README.md

```markdown
# 🏔️ SNO - Premium Ski Apparel E-commerce

Modern, luksuriøs e-handelsside for SNO ski-klær, bygget med React, Vite, Tailwind CSS og Framer Motion.

## ✨ Funksjoner

- 🎨 Apple-inspirert design med smooth animasjoner
- 🛒 Fullt funksjonell handlekurv
- 💳 Demo checkout med Vipps og PayPal
- 📱 Responsiv design (mobil, tablet, desktop)
- ❄️ Toggle-bar snøeffekt
- 🔍 Søk og filter produkter
- 🎯 Scroll-aktiverte animasjoner
- 💾 React state management (ingen localStorage)

## 🚀 Kom i gang

### Installer avhengigheter:
```bash
npm install
```

### Start utviklingsserver:
```bash
npm run dev
```

Åpne [http://localhost:5173](http://localhost:5173) i nettleseren.

### Bygg for produksjon:
```bash
npm run build
```

### Forhåndsvis produksjonsbygg:
```bash
npm run preview
```

## 📦 Teknologi

- **React 18** - UI Framework
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Framer Motion** - Animasjoner

## 🌐 Deploy til GitHub Pages

1. Oppdater `base` i `vite.config.js` til ditt repo-navn: `base: '/repo-navn/'`
2. Installer gh-pages: `npm install --save-dev gh-pages`
3. Legg til i `package.json` under `scripts`:
```json
"predeploy": "npm run build",
"deploy": "gh-pages -d dist"
```
4. Deploy: `npm run deploy`

## 📝 Lisens

© 2025 SNO. Alle rettigheter reservert.

Made with ❤️ in Norway 🇳🇴
```

---

## 🚀 Installasjonsinstruksjoner

1. **Opprett ny mappe og naviger inn:**
```bash
mkdir sno-ecommerce
cd sno-ecommerce
```

2. **Opprett alle filene ovenfor** (kopier innholdet til riktig filstruktur)

3. **Installer avhengigheter:**
```bash
npm install
```

4. **Start utviklingsserver:**
```bash
npm run dev
```

5. **Push til GitHub:**
```bash
git init
git add .
git commit -m "Initial commit - SNO e-commerce starter"
# Legg til remote (erstatt <your-repo-url> med ditt repo)
git remote add origin <your-repo-url>
git branch -M main
git push -u origin main
