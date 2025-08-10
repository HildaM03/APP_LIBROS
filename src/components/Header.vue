<template>
  <header class="header-container">
    <div class="logo-container" @click="$router.push('/')">
      <img src="https://i.pinimg.com/originals/85/54/bf/8554bf6de5d3cd027adf1e474165b9a1.jpg" alt="Logo Librería Online" class="logo">
      <div class="logo-text">
        <h1>Librería Online</h1>
        <p>Donde cada libro es una aventura</p>
      </div>
    </div>

    <div class="carrito-container">
      <button @click="toggleCarrito" class="carrito-btn">
        <span class="carrito-icon">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="9" cy="21" r="1"></circle>
            <circle cx="20" cy="21" r="1"></circle>
            <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path>
          </svg>
          <span class="badge">{{ totalItems }}</span>
        </span>
        <span class="carrito-text">Mi Carrito</span>
      </button>

      <transition name="fade">
        <div v-if="mostrarCarrito" class="carrito-dropdown">
          <div class="carrito-header">
            <h3>Tu Carrito de Compras</h3>
            <button @click="cerrarCarrito" class="close-btn">
              &times;
            </button>
          </div>

          <div v-if="carrito.length === 0" class="empty-cart">
            <img src="https://cdn.dribbble.com/users/5107895/screenshots/14532312/media/a7e6c2e9333d0989e3a54c95dd8321d7.gif" alt="Carrito vacío" class="empty-cart-img">
            <p>Tu carrito está vacío</p>
            <router-link to="/" class="btn-explorar">Explorar Libros</router-link>
          </div>

          <div v-else>
            <div class="carrito-items">
              <div v-for="item in carrito" :key="item.id" class="carrito-item">
                <img :src="item.imagen" :alt="item.nombre" class="item-img">
                <div class="item-details">
                  <h4>{{ item.nombre }}</h4>
                  <p class="autor">{{ item.autor }}</p>
                  <div class="item-controls">
                    <div class="quantity-controls">
                      <button @click.stop="decrementarCantidad(item.id)" class="qty-btn">-</button>
                      <span class="quantity">{{ item.cantidad }}</span>
                      <button @click.stop="incrementarCantidad(item.id)" class="qty-btn">+</button>
                    </div>
                    <p class="price">${{ (item.precio * item.cantidad).toLocaleString('es-AR') }}</p>
                  </div>
                </div>
                <button @click.stop="eliminarItem(item.id)" class="remove-btn">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <line x1="18" y1="6" x2="6" y2="18"></line>
                    <line x1="6" y1="6" x2="18" y2="18"></line>
                  </svg>
                </button>
              </div>
            </div>

            <div class="carrito-summary">
              <div class="summary-row">
                <span>Subtotal:</span>
                <span>${{ subtotal.toLocaleString('es-AR') }}</span>
              </div>
              <div class="summary-row">
                <span>Envío:</span>
                <span>{{ envio === 0 ? 'Gratis' : `$${envio.toLocaleString('es-AR')}` }}</span>
              </div>
              <div class="summary-row total">
                <span>Total:</span>
                <span>${{ totalCarrito.toLocaleString('es-AR') }}</span>
              </div>

              <button @click="realizarCompra" class="checkout-btn">
                Finalizar Compra
              </button>
              <button @click="vaciarCarrito" class="vaciar-btn">
                Vaciar Carrito
              </button>
            </div>
          </div>
        </div>
      </transition>
    </div>
  </header>
</template>

<script>
export default {
  props: {
    carrito: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      mostrarCarrito: false,
      envio: 0
    }
  },
  computed: {
    totalItems() {
      return this.carrito.reduce((total, item) => total + item.cantidad, 0);
    },
    subtotal() {
      return this.carrito.reduce((total, item) => total + (item.precio * item.cantidad), 0);
    },
    totalCarrito() {
      return this.subtotal + this.envio;
    }
  },
  methods: {
    toggleCarrito() {
      this.mostrarCarrito = !this.mostrarCarrito;
    },
    cerrarCarrito() {
      this.mostrarCarrito = false;
    },
    incrementarCantidad(id) {
      this.$emit('incrementar-cantidad', id);
    },
    decrementarCantidad(id) {
      this.$emit('decrementar-cantidad', id);
    },
    eliminarItem(id) {
      this.$emit('eliminar-item', id);
    },
    vaciarCarrito() {
      this.$emit('vaciar-carrito');
    },
    realizarCompra() {
      this.$emit('realizar-compra');
      this.mostrarCarrito = false;
    }
  }
}
</script>

<style scoped>
/* Tus estilos existentes permanecen igual */
.header-container {
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  color: white;
  padding: 15px 5%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.logo-container {
  display: flex;
  align-items: center;
  gap: 15px;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.logo-container:hover {
  transform: scale(1.02);
}

.logo {
  height: 60px;
  width: 60px;
  border-radius: 50%;
  border: 2px solid #f8d56b;
  padding: 3px;
  background: white;
  object-fit: cover;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.logo-text h1 {
  margin: 0;
  font-size: 1.8rem;
  font-weight: 700;
  background: linear-gradient(to right, #f8d56b, #f5b041);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  letter-spacing: 1px;
}

.logo-text p {
  margin: 0;
  font-size: 0.9rem;
  color: #d1d5db;
  font-style: italic;
  letter-spacing: 0.5px;
}

.carrito-container {
  position: relative;
}

.carrito-btn {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  border-radius: 30px;
  padding: 10px 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
  backdrop-filter: blur(5px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.carrito-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.carrito-icon {
  position: relative;
}

.badge {
  position: absolute;
  top: -8px;
  right: -8px;
  background: #e74c3c;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.7rem;
  font-weight: bold;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.1); }
  100% { transform: scale(1); }
}

.carrito-text {
  font-weight: 500;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}

.carrito-dropdown {
  position: absolute;
  right: 0;
  top: 60px;
  width: 380px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
  color: #333;
  overflow: hidden;
  z-index: 1001;
  border: 1px solid #e1e1e1;
}

.carrito-header {
  padding: 15px 20px;
  background: #f8f9fa;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #eee;
}

.carrito-header h3 {
  margin: 0;
  font-size: 1.2rem;
  color: #2c3e50;
  font-weight: 600;
}

.close-btn {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #6c757d;
  transition: color 0.2s;
  padding: 0 5px;
}

.close-btn:hover {
  color: #e74c3c;
}

.empty-cart {
  padding: 30px;
  text-align: center;
}

.empty-cart-img {
  width: 200px;
  height: auto;
  margin-bottom: 15px;
  border-radius: 8px;
}

.empty-cart p {
  color: #6c757d;
  margin-bottom: 20px;
  font-size: 1rem;
}

.btn-explorar {
  background: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  text-decoration: none;
  font-weight: 500;
  transition: all 0.3s;
  display: inline-block;
}

.btn-explorar:hover {
  background: #369f6e;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.carrito-items {
  max-height: 350px;
  overflow-y: auto;
  padding: 10px;
}

.carrito-item {
  display: flex;
  gap: 15px;
  padding: 15px;
  border-bottom: 1px solid #f1f1f1;
  position: relative;
  transition: background 0.2s;
}

.carrito-item:hover {
  background: #f9f9f9;
}

.item-img {
  width: 60px;
  height: 80px;
  object-fit: cover;
  border-radius: 4px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.item-details {
  flex: 1;
}

.item-details h4 {
  margin: 0 0 5px 0;
  font-size: 0.95rem;
  color: #2c3e50;
  font-weight: 600;
}

.autor {
  margin: 0;
  font-size: 0.8rem;
  color: #6c757d;
}

.item-controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 10px;
}

.quantity-controls {
  display: flex;
  align-items: center;
  gap: 8px;
}

.qty-btn {
  width: 25px;
  height: 25px;
  border-radius: 50%;
  border: 1px solid #ddd;
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s;
  font-weight: bold;
}

.qty-btn:hover {
  background: #f8f9fa;
  border-color: #42b983;
  color: #42b983;
}

.quantity {
  min-width: 20px;
  text-align: center;
}

.price {
  font-weight: bold;
  color: #2c3e50;
  margin: 0;
  font-size: 0.95rem;
}

.remove-btn {
  background: none;
  border: none;
  color: #6c757d;
  cursor: pointer;
  transition: all 0.2s;
  align-self: flex-start;
  padding: 5px;
  border-radius: 50%;
}

.remove-btn:hover {
  background: #f8f9fa;
  color: #e74c3c;
  transform: rotate(90deg);
}

.carrito-summary {
  padding: 20px;
  background: #f8f9fa;
  border-top: 1px solid #eee;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  font-size: 0.95rem;
}

.summary-row.total {
  font-weight: bold;
  font-size: 1.1rem;
  margin: 15px 0;
  padding-top: 10px;
  border-top: 1px solid #ddd;
}

.checkout-btn {
  width: 100%;
  padding: 12px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 5px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s;
  margin-bottom: 10px;
  font-size: 1rem;
  letter-spacing: 0.5px;
}

.checkout-btn:hover {
  background: #369f6e;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.vaciar-btn {
  width: 100%;
  padding: 10px;
  background: none;
  border: 1px solid #e74c3c;
  color: #e74c3c;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 500;
}

.vaciar-btn:hover {
  background: #e74c3c;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s, transform 0.3s;
}
.fade-enter, .fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

@media (max-width: 768px) {
  .header-container {
    padding: 10px 5%;
    flex-direction: column;
    gap: 15px;
  }
  
  .logo-text h1 {
    font-size: 1.5rem;
  }
  
  .logo-text p {
    display: block;
    font-size: 0.8rem;
  }
  
  .carrito-dropdown {
    width: 100vw;
    right: 0;
    top: 140px;
    border-radius: 0;
  }
  
  .logo {
    height: 50px;
    width: 50px;
  }
}
</style>