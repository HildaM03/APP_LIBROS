<template>
  <div id="app">
    <Header 
      :carrito="carrito" 
      @vaciar-carrito="vaciarCarrito"
      @eliminar-item="eliminarItem"
      @incrementar-cantidad="incrementarCantidad"
      @decrementar-cantidad="decrementarCantidad"
    />
    <main>
      <div class="search-container">
        <input 
          type="text" 
          v-model="searchQuery" 
          placeholder="Buscar libros por título o autor..." 
          class="search-input"
          @input="filtrarLibros"
        >
        <button class="search-btn">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="8"></circle>
            <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
          </svg>
        </button>
      </div>

      <div class="libros-container">
        <Libro 
          v-for="libro in librosFiltrados" 
          :key="libro.id" 
          :libro="libro" 
          @agregar-al-carrito="agregarAlCarrito" 
        />
      </div>
    </main>
    <Footer />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import Libro from './components/Libro.vue'
import { libros } from './data/libros.js'

export default {
  name: 'App',
  components: {
    Header,
    Footer,
    Libro
  },
  data() {
    return {
      libros: libros,
      carrito: [],
      searchQuery: '',
      librosFiltrados: libros
    }
  },
  created() {
    const carritoGuardado = localStorage.getItem('carrito');
    if (carritoGuardado) {
      this.carrito = JSON.parse(carritoGuardado);
    }
  },
  methods: {
    filtrarLibros() {
      if (!this.searchQuery) {
        this.librosFiltrados = this.libros;
        return;
      }
      
      const query = this.searchQuery.toLowerCase();
      this.librosFiltrados = this.libros.filter(libro => 
        libro.nombre.toLowerCase().includes(query) || 
        libro.autor.toLowerCase().includes(query)
      );
    },
    agregarAlCarrito(libro) {
      const itemExistente = this.carrito.find(item => item.id === libro.id);
      
      if (itemExistente) {
        itemExistente.cantidad++;
      } else {
        this.carrito.push({ ...libro, cantidad: 1 });
      }
      
      this.guardarCarrito();
      this.mostrarNotificacion(`${libro.nombre} agregado al carrito`);
    },
    vaciarCarrito() {
      this.carrito = [];
      this.guardarCarrito();
      this.mostrarNotificacion('Carrito vaciado');
    },
    eliminarItem(id) {
      this.carrito = this.carrito.filter(item => item.id !== id);
      this.guardarCarrito();
      this.mostrarNotificacion('Libro eliminado del carrito');
    },
    incrementarCantidad(id) {
      const item = this.carrito.find(item => item.id === id);
      if (item) {
        item.cantidad++;
        this.guardarCarrito();
      }
    },
    decrementarCantidad(id) {
      const item = this.carrito.find(item => item.id === id);
      if (item) {
        if (item.cantidad > 1) {
          item.cantidad--;
        } else {
          this.carrito = this.carrito.filter(item => item.id !== id);
        }
        this.guardarCarrito();
      }
    },
    guardarCarrito() {
      localStorage.setItem('carrito', JSON.stringify(this.carrito));
    },
    mostrarNotificacion(mensaje) {
      alert(mensaje);
    }
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f5f7fa;
  background-image: 
    linear-gradient(to bottom, rgba(241, 245, 249, 0.8) 0%, rgba(226, 232, 240, 0.8) 100%),
    url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5z' opacity='0.05' fill='%231e3c72'/%3E%3C/svg%3E");
}

main {
  flex: 1;
  padding: 20px;
}

.search-container {
  max-width: 1200px;
  margin: 0 auto 20px;
  display: flex;
  position: relative;
  width: 100%;
}

.search-input {
  width: 100%;
  padding: 12px 20px;
  padding-right: 50px;
  border: 1px solid #e1e1e1;
  border-radius: 30px;
  font-size: 1rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: all 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #2a5298;
  box-shadow: 0 2px 12px rgba(42, 82, 152, 0.2);
}

.search-btn {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  color: #2a5298;
}

.libros-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
  max-width: 1200px;
  margin: 0 auto;
  background-color: rgba(255, 255, 255, 0.9);
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 6px rgba(30, 60, 114, 0.1);
}

@media (max-width: 768px) {
  .search-container {
    padding: 0 15px;
  }
  
  .search-input {
    padding: 10px 15px;
    padding-right: 45px;
  }
}
</style>