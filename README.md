# MR-CHIPS
// tailwind.config.ts
const config = {
  theme: {
    extend: {
      colors: {
        potatoGold: '#F2B440',
        ketchupRed: '#C41E3A',
        crispWhite: '#FFFFFF',
        deepCharcoal: '#1A1A1A',
      },
      animation: {
        'steam': 'steam 3s ease-in-out infinite',
        'float': 'float 6s ease-in-out infinite',
      },
      keyframes: {
        steam: {
          '0%, 100%': { transform: 'translateY(0) scale(1)', opacity: 0 },
          '50%': { transform: 'translateY(-20px) scale(1.2)', opacity: 0.5 },
        },
        float: {
          '0%, 100%': { transform: 'translateY(0px)' },
          '50%': { transform: 'translateY(-15px)' },
        }
      }
    },
  },
}
export default config;
"use client";

import React, { useState } from 'react';
import { motion } from 'framer-motion';
import { ShoppingCart, Flame, MapPin, Phone, MessageCircle } from 'lucide-react';

const MR_CHIPS_WA = "263XXXXXXXXX"; // Replace with actual number

export default function MrChipsGweru() {
  const [cart, setCart] = useState<string[]>([]);

  const flavors = [
    { id: 'salted', name: 'Classic Salted', heat: 0, desc: 'Pure Gweru gold.' },
    { id: 'peri', name: 'Peri-Peri Blaze', heat: 3, desc: 'The local fire.' },
    { id: 'sour', name: 'Sour Cream & Chive', heat: 0, desc: 'Cool & zesty.' },
  ];

  const generateWhatsAppLink = () => {
    const message = cart.length > 0 
      ? `Hi Mr. Chips! I'm hungry for: ${cart.join(", ")}. What's fresh today?`
      : "Hi Mr. Chips! I'm hungry for some Gweru gold. What's fresh today?";
    return `https://wa.me/${MR_CHIPS_WA}?text=${encodeURIComponent(message)}`;
  };

  return (
    <div className="min-h-screen bg-crispWhite text-deepCharcoal font-sans selection:bg-potatoGold">
      
      {/* ⚡️ ULTRA-LITE HEADER */}
      <header className="sticky top-0 z-50 bg-crispWhite/80 backdrop-blur-md border-b border-potatoGold/20 px-6 py-4 flex justify-between items-center">
        <h1 className="text-2xl font-black italic tracking-tighter text-ketchupRed">MR. CHIPS <span className="text-potatoGold">GWERU</span></h1>
        <a href={generateWhatsAppLink()} className="bg-green-500 text-white p-2 rounded-full animate-bounce">
          <MessageCircle size={24} />
        </a>
      </header>

      {/* 🔥 HERO SECTION: THE 3-SECOND SIZZLE */}
      <section className="relative overflow-hidden bg-potatoGold px-6 py-20 text-center">
        <motion.div 
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          className="relative z-10"
        >
          <h2 className="text-6xl md:text-8xl font-black text-white uppercase leading-none drop-shadow-lg">
            The Crunch <br/> Of Gweru
          </h2>
          <p className="mt-4 text-ketchupRed font-bold text-xl uppercase tracking-widest">Freshly Sliced • Locally Grown</p>
          
          <button className="mt-8 bg-ketchupRed text-white px-8 py-4 rounded-full font-black text-xl hover:scale-105 transition-transform shadow-xl">
            VIEW TODAY'S BATCH
          </button>
        </motion.div>

        {/* INTERACTIVE SVG CHIP (Animated & Light) */}
        <motion.div 
          animate={{ rotate: [0, 10, -10, 0], y: [0, -20, 0] }}
          transition={{ duration: 5, repeat: Infinity }}
          className="absolute top-10 right-[-20px] opacity-30 md:opacity-100"
        >
          <svg width="200" height="150" viewBox="0 0 200 150" fill="none" xmlns="http://www.w3.org/2000/svg">
            <ellipse cx="100" cy="75" rx="80" ry="50" fill="#F2B440" stroke="#C41E3A" strokeWidth="2" />
            <path d="M40 75C60 65 140 85 160 75" stroke="#C41E3A" strokeOpacity="0.3" strokeWidth="4" />
          </svg>
        </motion.div>
      </section>

      {/* 🍟 FLAVOUR GRID */}
      <section className="px-6 py-16 max-w-6xl mx-auto">
        <h3 className="text-3xl font-black mb-8 border-l-8 border-ketchupRed pl-4">PICK YOUR HEAT</h3>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {flavors.map((f) => (
            <div key={f.id} className="border-4 border-potatoGold p-6 rounded-3xl relative overflow-hidden group">
              <div className="flex justify-between items-start mb-4">
                <h4 className="text-2xl font-black uppercase">{f.name}</h4>
                <div className="flex">
                  {[...Array(f.heat)].map((_, i) => <Flame key={i} size={20} className="fill-ketchupRed text-ketchupRed" />)}
                </div>
              </div>
              <p className="mb-6 opacity-70">{f.desc}</p>
              <button 
                onClick={() => setCart([...cart, f.name])}
                className="w-full bg-deepCharcoal text-white py-3 rounded-xl font-bold active:bg-potatoGold transition-colors flex justify-center gap-2"
              >
                <ShoppingCart size={20} /> Add to Order
              </button>
            </div>
          ))}
        </div>
      </section>

      {/* 🇿🇼 LOCAL PRIDE SECTION */}
      <section className="bg-deepCharcoal text-crispWhite px-6 py-16 text-center">
        <h3 className="text-4xl font-black text-potatoGold mb-4">FROM OUR SOIL TO YOUR FOIL</h3>
        <p className="max-w-2xl mx-auto text-lg opacity-80">
          We partner with Gweru's finest farmers to bring you potatoes that are harvested in the morning and crunched by the afternoon. 
          <strong> No preservatives, just passion.</strong>
        </p>
        <div className="flex justify-center gap-4 mt-8">
           <div className="flex items-center gap-2 bg-white/10 px-4 py-2 rounded-full">
             <MapPin size={18} className="text-potatoGold"/> <span>Mkoba, Gweru</span>
           </div>
        </div>
      </section>

      {/* 📲 FLOATING CONVERSION BUTTON */}
      <footer className="fixed bottom-6 right-6 left-6 md:left-auto md:w-80 z-50">
        <a 
          href={generateWhatsAppLink()}
          className="flex items-center justify-between bg-green-600 text-white p-4 rounded-2xl shadow-2xl hover:bg-green-700 transition-all scale-100 active:scale-95"
        >
          <div className="flex flex-col">
            <span className="text-xs uppercase font-bold opacity-80">Ready to Eat?</span>
            <span className="text-lg font-black">ORDER ON WHATSAPP</span>
          </div>
          <MessageCircle size={32} />
        </a>
      </footer>
    </div>
  );
}

