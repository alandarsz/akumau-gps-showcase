<template>
  <div class="min-h-screen bg-gray-100 flex items-center justify-center p-4 font-sans text-gray-800">
    <div class="bg-white rounded-2xl shadow-xl w-full max-w-md overflow-hidden">
      <!-- Tabs Header -->
      <div class="flex border-b">
        <button 
          @click="tab = 'upload'"
          class="flex-1 py-3 text-sm font-medium flex items-center justify-center gap-2 transition-colors"
          :class="tab === 'upload' ? 'text-blue-600 border-b-2 border-blue-600' : 'text-gray-500 hover:text-gray-700'"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" /></svg>
          Upload
        </button>
        <button 
          @click="tab = 'search'"
          class="flex-1 py-3 text-sm font-medium flex items-center justify-center gap-2 transition-colors"
          :class="tab === 'search' ? 'text-blue-600 border-b-2 border-blue-600' : 'text-gray-500 hover:text-gray-700'"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" /></svg>
          Cari Gambar
        </button>
      </div>

      <div class="p-6">
        <!-- PANEL UPLOAD -->
        <div v-if="tab === 'upload'" class="animate-fade-in">
          <div class="text-center mb-6">
            <h2 class="text-xl font-bold text-blue-700">Upload Gambar</h2>
            <p class="text-sm text-gray-500">Simpan foto secara aman (Secure Dummy)</p>
          </div>

          <div class="space-y-4">
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Nomor Resi / CSN</label>
              <div class="relative">
                <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                  <svg class="h-5 w-5 text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 7h.01M7 3h5c.512 0 1.024.195 1.414.586l7 7a2 2 0 010 2.828l-7 7a2 2 0 01-2.828 0l-7-7A1.994 1.994 0 013 12V7a4 4 0 014-4z" /></svg>
                </div>
                <input 
                  v-model="consignmentNumber"
                  type="text" 
                  class="pl-10 w-full border-gray-300 rounded-lg shadow-sm focus:ring-blue-500 focus:border-blue-500 border p-2"
                  placeholder="Contoh: WAX123456"
                >
              </div>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-1">Pilih Foto</label>
              <div class="relative border-2 border-dashed border-gray-300 rounded-lg p-4 hover:bg-gray-50 transition cursor-pointer text-center">
                <input 
                  type="file" 
                  class="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
                  accept=".jpg, .png, image/*"
                  @change="onFileSelected"
                >
                <div v-if="!previewUrl" class="flex flex-col items-center">
                  <svg class="mx-auto h-12 w-12 text-gray-400" stroke="currentColor" fill="none" viewBox="0 0 48 48"><path d="M28 8H12a4 4 0 00-4 4v20m32-12v8m0 0v8a4 4 0 01-4 4H12a4 4 0 01-4-4v-4m32-4l-3.172-3.172a4 4 0 00-5.656 0L28 28M8 32l9.172-9.172a4 4 0 015.656 0L28 28m0 0l4 4m4-24h8m-4-4v8m-12 4h.02" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" /></svg>
                  <p class="mt-1 text-sm text-gray-600">Klik atau drag foto kesini</p>
                </div>
                <div v-else class="text-center">
                  <img :src="previewUrl" class="h-32 mx-auto rounded-lg object-cover shadow-sm" />
                </div>
              </div>
            </div>

            <button 
              @click="uploadImage"
              :disabled="!base64Image || !consignmentNumber || loading"
              class="w-full flex justify-center py-2.5 px-4 border border-transparent rounded-full shadow-sm text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 disabled:opacity-50 disabled:cursor-not-allowed transition-all"
            >
              <svg v-if="loading" class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg>
              {{ loading ? 'Mengunggah...' : 'Upload ke Server' }}
            </button>
          </div>

          <!-- Hasil Response Upload -->
          <div v-if="finalUrl" class="mt-4 bg-blue-50 border border-blue-200 text-blue-900 rounded-lg p-4 animate-fade-in">
            <div class="flex items-center gap-2 mb-1 text-green-600 font-bold">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
              Berhasil di-generate!
            </div>
            <div class="text-xs text-gray-600 font-mono mb-1">Number: {{ responseNumber }}</div>
            <div class="text-xs text-gray-600 font-mono break-all mb-3">URL: {{ finalUrl }}</div>
            
            <button 
              @click="copyToClipboard(finalUrl)"
              class="flex items-center gap-1 text-xs font-medium text-blue-700 bg-blue-100 hover:bg-blue-200 py-1 px-3 rounded-md transition-colors"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg>
              Copy Link
            </button>
          </div>
        </div>

        <!-- PANEL SEARCH -->
        <div v-if="tab === 'search'" class="animate-fade-in">
          <div class="text-center mb-6">
            <h2 class="text-xl font-bold text-blue-700">Cari Gambar</h2>
            <p class="text-sm text-gray-500">Cari link foto rahasia berdasarkan Resi</p>
          </div>

          <div class="space-y-4">
            <div>
              <div class="relative">
                <input 
                  v-model="searchResi"
                  @keyup.enter="searchImage"
                  type="text" 
                  class="w-full border-gray-300 rounded-lg shadow-sm focus:ring-blue-500 focus:border-blue-500 border p-2 pr-10"
                  placeholder="Masukkan Nomor Resi"
                >
                <div class="absolute inset-y-0 right-0 pr-3 flex items-center cursor-pointer text-gray-400 hover:text-blue-500" @click="searchImage">
                  <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" /></svg>
                </div>
              </div>
            </div>

            <button 
              @click="searchImage"
              :disabled="searchLoading"
              class="w-full flex justify-center py-2.5 px-4 border border-transparent rounded-full shadow-sm text-sm font-medium text-white bg-teal-500 hover:bg-teal-600 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-teal-500 disabled:opacity-50 transition-all"
            >
              <svg v-if="searchLoading" class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg>
              {{ searchLoading ? 'Mencari...' : 'Cari Sekarang' }}
            </button>
          </div>

          <!-- Hasil Search -->
          <div v-if="searchResults.length > 0" class="mt-6 max-h-64 overflow-y-auto space-y-2 pr-1 custom-scrollbar">
            <div v-for="(item, index) in searchResults" :key="index" class="border rounded-lg p-3 bg-white flex justify-between items-center shadow-sm hover:shadow-md transition-shadow">
              <div>
                <div class="font-bold text-blue-700 text-sm">{{ item.resi }}</div>
                <div class="text-xs text-gray-500">{{ item.created_at }}</div>
              </div>
              <button @click="openLink(item.url)" class="text-blue-500 hover:text-blue-700 p-2 rounded-full hover:bg-blue-50 transition-colors" title="Buka Gambar">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"></path></svg>
              </button>
            </div>
          </div>

          <div v-else-if="hasSearched && !searchLoading" class="text-center mt-8 text-gray-500">
            <svg class="w-12 h-12 mx-auto text-gray-300 mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
            <div class="text-sm">Tidak ada gambar ditemukan untuk resi ini.</div>
          </div>
        </div>
      </div>
      
      <!-- Footer Toast Notification -->
      <transition name="toast">
        <div v-if="toastMessage" class="fixed bottom-4 left-1/2 transform -translate-x-1/2 px-4 py-2 rounded-full shadow-lg text-white text-sm font-medium z-50 flex items-center gap-2" :class="toastColor">
          <svg v-if="toastType === 'success'" class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
          <svg v-else-if="toastType === 'error'" class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
          {{ toastMessage }}
        </div>
      </transition>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      tab: 'upload',
      // Upload Data
      consignmentNumber: 'WAX' + Math.floor(Math.random() * 1000000),
      imageFile: null,
      previewUrl: null,
      base64Image: null,
      loading: false,
      finalUrl: null,
      responseNumber: null,
      responseJwt: null,

      // Search Data
      searchResi: '',
      searchResults: [],
      searchLoading: false,
      hasSearched: false,
      
      // Toast
      toastMessage: '',
      toastColor: 'bg-gray-800',
      toastType: 'info',
      toastTimeout: null
    }
  },
  methods: {
    showToast(message, type = 'info') {
      this.toastMessage = message;
      this.toastType = type;
      if (type === 'success') this.toastColor = 'bg-green-600';
      else if (type === 'error') this.toastColor = 'bg-red-600';
      else this.toastColor = 'bg-blue-600';
      
      clearTimeout(this.toastTimeout);
      this.toastTimeout = setTimeout(() => {
        this.toastMessage = '';
      }, 3000);
    },
    
    onFileSelected(event) {
      this.finalUrl = null;
      const file = event.target.files[0];
      if (!file) {
        this.previewUrl = null;
        this.base64Image = null;
        return;
      }
      this.previewUrl = URL.createObjectURL(file);
      const reader = new FileReader();
      reader.onload = (e) => {
        this.base64Image = e.target.result;
      };
      reader.readAsDataURL(file);
    },

    generateUUID() {
      return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
        var r = Math.random() * 16 | 0, v = c == 'x' ? r : (r & 0x3 | 0x8);
        return v.toString(16);
      });
    },

    async uploadImage() {
      if (!this.base64Image || !this.consignmentNumber) return;
      this.loading = true;
      
      // MOCK API DELAY
      setTimeout(() => {
        // Generate Dummy Data
        const fakeUUID = this.generateUUID();
        const fakeToken = this.generateUUID().replace(/-/g, '') + this.generateUUID().replace(/-/g, '');
        const finalUrl = `https://secure-file.wahana.com/api/v1/get-foto?id=${fakeUUID}&token=${fakeToken}`;
        
        // Simpan ke LocalStorage agar bisa di search nanti
        let storedData = JSON.parse(localStorage.getItem('secure_photos') || '[]');
        
        const newRecord = {
          resi: this.consignmentNumber,
          url: finalUrl,
          raw_image: this.base64Image,
          created_at: new Date().toLocaleString('id-ID')
        };
        
        storedData.push(newRecord);
        localStorage.setItem('secure_photos', JSON.stringify(storedData));

        this.finalUrl = finalUrl;
        this.responseNumber = this.consignmentNumber;
        this.responseJwt = fakeToken;
        
        this.showToast('Upload berhasil disimulasikan!', 'success');
        this.loading = false;
        
        // Prepare new state
        this.consignmentNumber = 'WAX' + Math.floor(Math.random() * 1000000);
      }, 1500);
    },

    async searchImage() {
      if (!this.searchResi) {
        this.showToast('Masukkan nomor resi dulu ya', 'error');
        return;
      }
      this.searchLoading = true;
      this.hasSearched = true;
      
      // MOCK API DELAY
      setTimeout(() => {
        let storedData = JSON.parse(localStorage.getItem('secure_photos') || '[]');
        
        // Filter by resi (case insensitive, partial match)
        this.searchResults = storedData.filter(item => 
          item.resi.toLowerCase().includes(this.searchResi.toLowerCase())
        );
        
        if (this.searchResults.length === 0) {
          this.showToast('Tidak ada data ditemukan', 'info');
        }
        
        this.searchLoading = false;
      }, 800);
    },

    openLink(url) {
      // Because we are in dummy mode, we can't actually open the "secure link".
      // Instead, we will simulate showing the raw image data from localStorage.
      
      // Find the image in localstorage
      let storedData = JSON.parse(localStorage.getItem('secure_photos') || '[]');
      const found = storedData.find(i => i.url === url);
      
      if(found && found.raw_image) {
         const newWindow = window.open();
         newWindow.document.write(`
           <html>
           <head><title>Secure Image Viewer</title></head>
           <body style="margin:0; background:#222; display:flex; align-items:center; justify-content:center; height:100vh;">
             <img src="${found.raw_image}" style="max-width:90%; max-height:90%; box-shadow: 0 0 20px rgba(0,0,0,0.5); border-radius: 8px;">
           </body>
           </html>
         `);
      } else {
         window.open(url, '_blank');
      }
    },

    copyToClipboard(text) {
      navigator.clipboard.writeText(text).then(() => {
        this.showToast('URL berhasil disalin!', 'success');
      }).catch(() => {
        // Fallback
        const el = document.createElement('textarea');
        el.value = text;
        document.body.appendChild(el);
        el.select();
        document.execCommand('copy');
        document.body.removeChild(el);
        this.showToast('URL berhasil disalin!', 'success');
      });
    }
  }
}
</script>

<style>
.animate-fade-in {
  animation: fadeIn 0.3s ease-in-out;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(5px); }
  to { opacity: 1; transform: translateY(0); }
}
.toast-enter-active, .toast-leave-active {
  transition: all 0.3s ease;
}
.toast-enter-from, .toast-leave-to {
  opacity: 0;
  transform: translate(-50%, 20px);
}
.custom-scrollbar::-webkit-scrollbar {
  width: 6px;
}
.custom-scrollbar::-webkit-scrollbar-track {
  background: #f1f1f1; 
  border-radius: 4px;
}
.custom-scrollbar::-webkit-scrollbar-thumb {
  background: #c1c1c1; 
  border-radius: 4px;
}
.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8; 
}
</style>
