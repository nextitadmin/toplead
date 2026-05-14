<template>
    <div class="bg-white text-gray-900">
  
      <!-- HERO -->
      <section class="mx-[32px] px-6 py-16">
  
        <p class="text-[14px] tracking-widest text-[#3C5D9C] font-bold mb-4">
          ENGAGEMENT
        </p>
  
        <h1 class="text-[72px] font-extrabold leading-tight text-[#172554] mb-6">
          Defining the next era of <br />
          <span class="text-[#3C5D9C]">market leadership.</span>
        </h1>
  
        <p class="text-gray-600 text-[18px] max-w-[640px]">
          Connect with our regional strategy hubs to discuss how TopLead can architect your organization’s sustainable competitive advantage.
        </p>
  
      </section>
  
      <!-- FORM SECTION -->
      <section class="mx-[32px] px-6 pb-20">
        <div class="grid md:grid-cols-2 bg-gray-50">
  
          <!-- FORM -->
          <form @submit.prevent="handleSubmit" class="p-10 space-y-6">
  
            <h2 class="text-[24px] font-bold text-[#172554]">
              Inquiry Protocol
            </h2>
  
            <!-- GRID -->
            <div class="grid grid-cols-2 gap-4">
  
              <div class="col-span-1">
                <label class="text-xs text-gray-400">FULL NAME</label>
                <input v-model="form.name" type="text" class="input" required />
              </div>
  
              <div>
                <label class="text-xs text-gray-400">CORPORATE EMAIL</label>
                <input v-model="form.email" type="email" class="input" required />
              </div>
  
              <div>
                <label class="text-xs text-gray-400">PHONE NUMBER</label>
                <input v-model="form.phone" type="text" class="input" />
              </div>
  
              <div>
                <label class="text-xs text-gray-400">SERVICE INTEREST</label>
                <select v-model="form.service" class="input">
                  <option>Executive Training</option>
                  <option>Consulting</option>
                  <option>Strategy</option>
                </select>
              </div>
  
            </div>
  
            <!-- TEXTAREA -->
            <div>
              <label class="text-xs text-gray-400">MESSAGE CONTEXT</label>
              <textarea v-model="form.message" rows="4" class="input"></textarea>
            </div>
  
            <button
              type="submit"
              class="bg-[#3C5D9C] text-white px-6 py-3 rounded-md text-sm font-medium"
            >
              Submit Inquiry →
            </button>
  
          </form>
  
          <!-- IMAGE -->
          <div class="bg-gray-300 min-h-[400px]"></div>
  
        </div>
      </section>
  
      <!-- REGIONAL HUBS -->
      <section class="mx-[32px] px-6 py-20">
  
        <div class="flex justify-between items-center mb-12">
          <div>
            <p class="text-xs text-[#3C5D9C] font-bold tracking-widest">
              REGIONAL HUBS
            </p>
  
            <h2 class="text-[32px] font-bold text-[#172554] mt-2">
              Operational Presence
            </h2>
          </div>
  
          <p class="text-gray-500 max-w-[400px] text-sm">
            Strategic consultation available across West Africa's primary economic corridors.
          </p>
        </div>
  
        <!-- GRID WITH DIVIDER -->
        <div class="border border-gray-200 h-[724px] border-0">
          <div class="grid md:grid-cols-2 divide-x divide-gray-200 bg-[#F0F4F7]">
  
            <!-- LAGOS -->
            <div class="p-10 flex flex-col gap-[24px]">
  
              <div class="w-[24px] h-[24px]"><img src="../assets/images /icons/Icon_16.png" alt=""></div>
  
              <h3 class="font-bold text-[#172554] text-[24px]">Lagos Hub</h3>
  
              <p class="text-[18px] text-gray-600">
                Level 14, Heritage Towers <br />
                Victoria Island, Lagos
              </p>
  
              <p class="text-[18px] text-gray-600">
                +234 (0) 1 234 5678 <br />
                lagos@toplead.com
              </p>
  
              <div class="h-[200px] mt-4 rounded-md overflow-hidden">
                    <iframe
                        class="w-full h-full border-0"
                        loading="lazy"
                        allowfullscreen
                        referrerpolicy="no-referrer-when-downgrade"
                        src="https://www.google.com/maps?q=Heritage+Towers+Victoria+Island+Lagos&output=embed">
                    </iframe>
                </div>
            </div>
  
            <!-- ABUJA -->
            <div class="p-10 flex flex-col gap-[24px]">
  
              <div class="w-[24px] h-[24px]"><img src="../assets/images /icons/Icon_16.png" alt=""></img></div>
  
              <h3 class="font-bold text-[#172554] text-[24px]">Abuja Hub</h3>
  
              <p class="text-[18px] text-gray-600">
                Summit Plaza, Suite 402 <br />
                Maitama District, Abuja
              </p>
  
              <p class="text-[18px] text-gray-600">
                +234 (0) 9 876 5432 <br />
                abuja@toplead.com
              </p>
  
              <div class="h-[200px] mt-4 rounded-md overflow-hidden">
                    <iframe
                        class="w-full h-full border-0"
                        loading="lazy"
                        allowfullscreen
                        referrerpolicy="no-referrer-when-downgrade"
                        src="https://www.google.com/maps?q=Summit+Plaza+Suite+402+Maitama+Abuja&output=embed">
                    </iframe>
                </div>
            </div>
  
          </div>
        </div>
  
      </section>
  
      <!-- CTA -->
      <section class="mx-[32px] px-6 pb-24 h-[482px]">
  
        <div class="bg-[#3C5D9C] text-white rounded-md p-[96px] h-[482px]">
  
          <h2 class="text-[48px] font-extrabold mb-4">
            Ready for the <br> transformation?
          </h2>
  
          <p class="text-blue-100 text-[18px] mb-6 max-w-[480px]">
            Schedule a private session with our senior partners to explore bespoke solutions.
          </p>
  
          <button class="bg-white text-[#172554] px-[40px] py-[20px] rounded-md text-[18px] font-bold">
            Book Strategy Session
          </button>
  
        </div>
  
      </section>
  
    </div>
  </template>
  
  <script setup>
  import { reactive } from 'vue'
  
  const form = reactive({
    name: '',
    email: '',
    phone: '',
    service: '',
    message: ''
  })
  
  const handleSubmit = () => {
    console.log('Form submitted:', form)
  
    // 👉 You will plug your API / email service here
  
    alert('Inquiry submitted successfully!')
  }
  </script>
  
  <style scoped>
  .input {
    width: 100%;
    padding: 12px;
    border-radius: 6px;
    border: 1px solid #e5e7eb;
    font-size: 14px;
  }
  </style>