<script setup>
// Données des chambres
const rooms = [
  {
    id: 1,
    name: 'Suite Junior',
    description: 'Un espace raffiné avec vue sur mer et balcon privé.',
    price: '45.000',
    image: 'https://images.unsplash.com/photo-1590490360182-c33d57733427?auto=format&fit=crop&q=80&w=800'
  },
  {
    id: 2,
    name: 'Suite Royale',
    description: 'Le summum du luxe avec jacuzzi et service de majordome.',
    price: '120.000',
    image: 'https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?auto=format&fit=crop&q=80&w=800'
  },
  {
    id: 3,
    name: 'Chambre Deluxe',
    description: 'Confort moderne et design contemporain pour vos séjours d\'affaires.',
    price: '30.000',
    image: 'https://images.unsplash.com/photo-1631049307264-da0ec9d70304?auto=format&fit=crop&q=80&w=800'
  }
];

// Fonction pour réserver via WhatsApp
const reserverWhatsApp = (chambreNom) => {
  const telephone = "229XXXXXXXX"; // Remplacez par le numéro de l'hôtel
  const message = `Bonjour Royal Palace, je souhaiterais réserver la chambre : ${chambreNom}. Pouvez-vous me donner les disponibilités ?`;
  const url = `https://wa.me/${telephone}?text=${encodeURIComponent(message)}`;
  window.open(url, '_blank');
};

// Données des services
const services = [
  { title: 'Piscine à Débordement', icon: '🏊‍♂️', desc: 'Détendez-vous dans notre piscine avec vue panoramique sur la ville.' },
  { title: 'Restaurant Gastronomique', icon: '🍽️', desc: 'Une cuisine raffinée préparée par nos chefs internationaux.' },
  { title: 'Espace Bien-être & Spa', icon: '✨', desc: 'Massages et soins pour une relaxation totale du corps et de l\'esprit.' },
  { title: 'Navette Aéroport', icon: '🚗', desc: 'Un service de transport privé disponible 24h/24 pour vos déplacements.' }
];
</script>

<template>
  <div>
    <nav class="absolute top-0 w-full z-50 flex justify-between items-center p-6 text-white bg-black/20 backdrop-blur-sm">
      <h1 class="text-2xl font-serif font-bold tracking-widest">ROYAL PALACE</h1>
      <div class="space-x-8 hidden md:flex font-medium">
        <a href="#" class="hover:text-amber-400 transition">Accueil</a>
        <a href="#chambres" class="hover:text-amber-400 transition">Chambres</a>
        <a href="#services" class="hover:text-amber-400 transition">Services</a>
      </div>
      <button @click="reserverWhatsApp('Générale')" class="bg-amber-500 hover:bg-amber-600 px-6 py-2 rounded-full text-black font-bold transition text-sm md:text-base">
        Réserver
      </button>
    </nav>

    <header class="relative h-screen flex items-center justify-center overflow-hidden">
      <img 
        src="https://images.unsplash.com/photo-1566073771259-6a8506099945?auto=format&fit=crop&q=80&w=2000" 
        alt="Lobby Hôtel" 
        class="absolute w-full h-full object-cover scale-105"
      >
      <div class="absolute inset-0 bg-black/40"></div>
      
      <div class="relative text-center text-white px-4">
        <span class="uppercase tracking-[0.3em] text-sm mb-4 block text-amber-400 font-semibold">Une expérience inoubliable</span>
        <h2 class="text-5xl md:text-7xl font-serif mb-6">Le Luxe au Cœur de <br> la Ville</h2>
        <p class="max-w-xl mx-auto text-lg mb-8 text-gray-200">
          Découvrez un refuge d'élégance et de confort raffiné. Profitez de services d'exception dans un cadre majestueux.
        </p>
        <div class="flex flex-col md:flex-row gap-4 justify-center">
          <a href="#chambres" class="bg-white text-black px-8 py-4 rounded-md font-bold hover:bg-gray-200 transition text-center">
            Explorer les chambres
          </a>
          <button class="border-2 border-white text-white px-8 py-4 rounded-md font-bold hover:bg-white/10 transition">
            Voir la Galerie
          </button>
        </div>
      </div>
    </header>

    <section id="chambres" class="py-24 px-6 max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <h3 class="text-amber-600 font-semibold tracking-widest uppercase text-sm mb-2">Hébergement</h3>
        <h2 class="text-4xl font-serif text-gray-900">Nos Chambres & Suites</h2>
        <div class="w-20 h-1 bg-amber-500 mx-auto mt-4"></div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
        <div v-for="room in rooms" :key="room.id" class="group">
          <div class="relative overflow-hidden rounded-xl shadow-lg mb-6">
            <img 
              :src="room.image" 
              :alt="room.name" 
              class="w-full h-80 object-cover group-hover:scale-110 transition duration-700"
            >
            <div class="absolute top-4 right-4 bg-black/70 backdrop-blur text-white px-4 py-2 rounded-lg text-sm font-bold">
              {{ room.price }} FCFA <span class="text-[10px] font-light">/ NUIT</span>
            </div>
          </div>
          
          <h4 class="text-2xl font-serif mb-3 text-gray-800">{{ room.name }}</h4>
          <p class="text-gray-600 text-sm leading-relaxed mb-6">
            {{ room.description }}
          </p>
          
          <button 
            @click="reserverWhatsApp(room.name)"
            class="w-full border-2 border-gray-900 py-3 rounded-md font-bold hover:bg-gray-900 hover:text-white transition duration-300"
          >
            RÉSERVER VIA WHATSAPP
          </button>
        </div>
      </div>
    </section>

    <section id="services" class="bg-gray-50 py-24 px-6">
      <div class="max-w-7xl mx-auto">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-16 items-center">
          <div>
            <h3 class="text-amber-600 font-semibold tracking-widest uppercase text-sm mb-2">Services Exclusifs</h3>
            <h2 class="text-4xl font-serif mb-6 text-gray-900">Plus qu'un simple séjour, <br> une immersion totale.</h2>
            <p class="text-gray-600 mb-8 leading-relaxed">
              Nous mettons un point d'honneur à offrir des prestations de classe mondiale. 
              Chaque détail est pensé pour que votre confort soit absolu.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div v-for="service in services" :key="service.title" class="flex gap-4">
                <span class="text-2xl">{{ service.icon }}</span>
                <div>
                  <h5 class="font-bold text-gray-800">{{ service.title }}</h5>
                  <p class="text-xs text-gray-500">{{ service.desc }}</p>
                </div>
              </div>
            </div>
          </div>
          <div class="relative">
            <div class="absolute -top-4 -left-4 w-full h-full border-2 border-amber-500 rounded-lg"></div>
            <img 
              src="https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&q=80&w=1000" 
              alt="Spa de l'hôtel" 
              class="relative rounded-lg shadow-2xl w-full h-[500px] object-cover"
            >
          </div>
        </div>
      </div>
    </section>

    <footer class="bg-gray-900 text-white py-12 px-6 text-center">
      <h2 class="text-2xl font-serif mb-4 tracking-widest">ROYAL PALACE</h2>
      <p class="text-gray-400 mb-6 italic">L'excellence au service de votre confort.</p>
      <div class="border-t border-gray-800 pt-8 text-sm text-gray-500">
        © 2026 Royal Palace Hotel - Créé avec élégance par Yazid.
      </div>
    </footer>
  </div>
</template>