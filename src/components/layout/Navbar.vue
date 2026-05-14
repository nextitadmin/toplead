<template>
    <header class="bg-white border-b border-gray-200">
      <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">

        <!-- Logo -->
        <h1 class="text-lg font-semibold text-gray-900 tracking-tight">
          TopLead
        </h1>

        <!-- Nav Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <router-link
            to="/"
            class="text-gray-600 hover:text-gray-900"
            exact-active-class="text-[#3C5D9C] border-b-2 border-[#3C5D9C] pb-1"
          >
            Home
          </router-link>
          <router-link
            to="/about"
            class="text-gray-600 hover:text-gray-900"
            exact-active-class="text-[#3C5D9C] border-b-2 border-[#3C5D9C] pb-1"
          >
            About
          </router-link>
          <router-link
            to="/services"
            class="text-gray-600 hover:text-gray-900"
            exact-active-class="text-[#3C5D9C] border-b-2 border-[#3C5D9C] pb-1"
          >
            Services
          </router-link>
          <router-link
            to="/training"
            class="text-gray-600 hover:text-gray-900"
            exact-active-class="text-[#3C5D9C] border-b-2 border-[#3C5D9C] pb-1"
          >
            Training
          </router-link>
          <router-link
            to="/contact"
            class="text-gray-600 hover:text-gray-900"
            exact-active-class="text-[#3C5D9C] border-b-2 border-[#3C5D9C] pb-1"
          >
            Contact
          </router-link>
        </nav>

        <!-- CTA -->
        <button class="bg-[#0D2B4E] hover:bg-[#3C5D9C] text-white text-sm font-medium px-5 py-2 rounded-md transition">
          Request a Consultation
        </button>

      </div>
    </header>
  </template>
