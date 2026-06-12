<template>
  <div class="page-container" :class="{ 'dark-theme': isDark }">
    <div class="presentation-wrapper">
      
      <!-- TITLE SECTION (like in Canva slide) -->
      <div class="slide-header">
        <div class="phase-badge">PHASE 02: BACKEND</div>
        <h1 class="main-title">Integrasi GPS <br><span class="highlight-text">Akumau</span></h1>
      </div>

      <!-- THE WIDGET -->
      <div class="widget-container">
        <!-- Sun/Moon icon top right -->
        <div class="theme-toggle" @click="isDark = !isDark">
          <svg v-if="!isDark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="5"/>
            <path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42"/>
          </svg>
          <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
          </svg>
        </div>

        <div class="widget-header">
          <h2>AKUMAU CORE INTEGRATION</h2>
          <p>Dashboard Monitoring Armada PT Wahana Prestasi Logistik</p>
        </div>

        <div class="widget-body">
          <div class="controls-row">
            <!-- Date Input 1 -->
            <div class="input-box date-box">
              <input type="text" v-model="batchFrom" readonly />
              <svg class="input-icon" viewBox="0 0 24 24" fill="currentColor">
                <path d="M19 4h-1V2h-2v2H8V2H6v2H5c-1.11 0-1.99.9-1.99 2L3 20a2 2 0 002 2h14c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 16H5V10h14v10zm0-12H5V6h14v2z"/>
              </svg>
            </div>

            <!-- Date Input 2 -->
            <div class="input-box date-box">
              <input type="text" v-model="batchTo" readonly />
              <svg class="input-icon" viewBox="0 0 24 24" fill="currentColor">
                <path d="M19 4h-1V2h-2v2H8V2H6v2H5c-1.11 0-1.99.9-1.99 2L3 20a2 2 0 002 2h14c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 16H5V10h14v10zm0-12H5V6h14v2z"/>
              </svg>
            </div>

            <!-- Armada Select -->
            <div class="input-box select-box">
              <select v-model="selectedArmada">
                <option value="all">-- Semua Armada --</option>
                <option v-for="a in armadaList" :key="a.id" :value="a.id">{{ a.name }}</option>
              </select>
              <svg class="input-icon select-caret" viewBox="0 0 24 24" fill="currentColor">
                <path d="M7 10l5 5 5-5z"/>
              </svg>
            </div>

            <!-- Sync Button -->
            <button class="sync-button" @click="startSync" :class="{ 'is-loading': isSyncing }">
              <span v-if="!isSyncing">SINKRONISASI</span>
              <svg v-else class="spinner" viewBox="0 0 24 24" fill="none">
                <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" opacity="0.25"></circle>
                <path d="M12 2a10 10 0 0110 10" stroke="currentColor" stroke-width="4" stroke-linecap="round"></path>
              </svg>
            </button>
          </div>

          <div class="widget-footer">
            <label class="checkbox-label">
              <input type="checkbox" v-model="showHistory" />
              <span class="custom-checkbox"></span>
              LIHAT RIWAYAT PENARIKAN LENGKAP
            </label>
          </div>
        </div>
      </div>

      <!-- ANIMATED RESULTS SECTION -->
      <transition name="slide-fade">
        <div class="results-container" v-if="showResults || isSyncing">
          
          <!-- Terminal Log (Shown if checkbox checked or syncing) -->
          <transition name="slide-fade">
            <div class="terminal-log" v-if="showHistory">
              <div class="term-header">
                <div class="term-dots">
                  <span class="tdot r"></span><span class="tdot y"></span><span class="tdot g"></span>
                  <span class="term-name">sync_process.log</span>
                </div>
                <div class="term-status" :class="{ active: isSyncing }">
                  {{ isSyncing ? '● RUNNING' : '○ IDLE' }}
                </div>
              </div>
              <div class="term-body" ref="logBox">
                <div v-for="(log, i) in logs" :key="i" class="log-line">
                  <span class="log-time">{{ log.time }}</span>
                  <span class="log-type" :class="log.type">[{{ log.type }}]</span>
                  <span class="log-msg" :class="log.type">{{ log.msg }}</span>
                </div>
                <div v-if="isSyncing" class="log-line blink">_</div>
              </div>
            </div>
          </transition>

          <!-- Data Table (Shown after sync complete) -->
          <transition name="slide-fade">
            <div class="data-section" v-if="showResults && !isSyncing">
              <div class="section-title">
                <h3>Data Armada Tersinkronisasi</h3>
                <div class="stats-badges">
                  <span class="badge blue">Total: {{ tableData.length }}</span>
                  <span class="badge green">Online: {{ tableData.filter(d => d.conn === 'Online').length }}</span>
                </div>
              </div>

              <div class="table-wrapper">
                <table class="armada-table">
                  <thead>
                    <tr>
                      <th>Armada</th>
                      <th>IMEI</th>
                      <th>Kecepatan</th>
                      <th>Koordinat</th>
                      <th>Status</th>
                      <th>Last Sync</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="(row, idx) in tableData" :key="idx" @click="selectedRow = row" :class="{ 'active-row': selectedRow && selectedRow.id === row.id }">
                      <td>
                        <div class="fw-bold">{{ row.name }}</div>
                        <div class="text-sm text-gray">{{ row.plate }}</div>
                      </td>
                      <td class="font-mono">{{ row.imei }}</td>
                      <td>
                        <span class="speed-indicator" :class="getSpeedClass(row.speed)">
                          {{ row.speed }} km/h
                        </span>
                      </td>
                      <td class="font-mono text-sm">
                        {{ row.lat.toFixed(4) }},<br>{{ row.lng.toFixed(4) }}
                      </td>
                      <td>
                        <span class="status-dot" :class="row.conn === 'Online' ? 'bg-green' : 'bg-red'"></span>
                        {{ row.conn }}
                      </td>
                      <td class="font-mono text-xs text-gray">{{ row.updated }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>

              <!-- Telemetry Card (Appears when clicking a row) -->
              <transition name="slide-fade">
                <div class="telemetry-card" v-if="selectedRow">
                  <div class="tele-header">
                    <h4>Live Telemetry - {{ selectedRow.plate }}</h4>
                    <button class="btn-close" @click="selectedRow = null">✕</button>
                  </div>
                  <div class="tele-grid">
                    <div class="tele-item">
                      <label>Altitude</label>
                      <div class="val">{{ selectedRow.alt }} m</div>
                    </div>
                    <div class="tele-item">
                      <label>Arah (Course)</label>
                      <div class="val">{{ selectedRow.course }}</div>
                    </div>
                    <div class="tele-item">
                      <label>Durasi Stop</label>
                      <div class="val" :class="{'text-red': selectedRow.stop !== '0 menit'}">{{ selectedRow.stop }}</div>
                    </div>
                    <div class="tele-item">
                      <label>Model GPS</label>
                      <div class="val text-sm">{{ selectedRow.model }}</div>
                    </div>
                    <div class="tele-item">
                      <label>Nomor SIM</label>
                      <div class="val font-mono">{{ selectedRow.sim }}</div>
                    </div>
                    <div class="tele-item">
                      <label>Lokasi Peta</label>
                      <div class="val">
                        <a :href="`https://maps.google.com/?q=${selectedRow.lat},${selectedRow.lng}`" target="_blank" class="map-link">Buka Maps ↗</a>
                      </div>
                    </div>
                  </div>
                </div>
              </transition>
            </div>
          </transition>

        </div>
      </transition>

    </div>
    
    <!-- Success Message Overlay -->
    <div class="toast-message" :class="{ 'show': showToast }">
      Data berhasil disinkronisasi dan disimpan ke LocalStorage!
    </div>
  </div>
</template>

<script>
const DUMMY_ARMADA = [
  { id: 'dgm001', name: 'DGM001', plate: 'B 9101 SEV', imei: '866793040283741', speed: 62, lat: -6.2088, lng: 106.8456, alt: 14, course: 'NE 042°', stop: '0 menit', sim: '0811234001', model: 'Teltonika FMB920', conn: 'Online' },
  { id: 'dgm002', name: 'DGM002', plate: 'B 9102 WRU', imei: '866793040283742', speed: 45, lat: -6.1944, lng: 106.8229, alt: 12, course: 'SW 214°', stop: '0 menit', sim: '0811234002', model: 'Teltonika FMB920', conn: 'Online' },
  { id: 'dgm003', name: 'DGM003', plate: 'B 9242 WRU', imei: '866793040283743', speed: 0,  lat: -6.3601, lng: 106.8270, alt: 10, course: '—', stop: '4j 12m', sim: '0811234003', model: 'Teltonika FMB130', conn: 'Offline' },
  { id: 'dgm004', name: 'DGM004', plate: 'B 9105 SEV', imei: '866793040283744', speed: 78, lat: -6.1751, lng: 106.8650, alt: 18, course: 'SE 128°', stop: '0 menit', sim: '0811234004', model: 'Teltonika FMB920', conn: 'Online' },
  { id: 'dgm005', name: 'DGM005', plate: 'B 9876 KLK', imei: '866793040283745', speed: 33, lat: -6.2297, lng: 106.7538, alt: 9,  course: 'NW 315°', stop: '0 menit', sim: '0811234005', model: 'Ruptela FM-Eco4', conn: 'Online' },
];

export default {
  name: 'App',
  data() {
    const today = new Date().toISOString().split('T')[0];
    let past = new Date(); past.setDate(past.getDate() - 7);
    const lastWeek = past.toISOString().split('T')[0];

    return {
      isDark: false,
      batchFrom: lastWeek,
      batchTo: today,
      selectedArmada: 'all',
      armadaList: DUMMY_ARMADA,
      isSyncing: false,
      showHistory: true, // Auto check history by default so user sees the cool animation
      showResults: false,
      showToast: false,
      logs: [],
      tableData: [],
      selectedRow: null
    }
  },
  mounted() {
    const saved = localStorage.getItem('akumau_tableData');
    if (saved) {
      this.tableData = JSON.parse(saved);
      this.showResults = true;
    }
  },
  methods: {
    getSpeedClass(speed) {
      if (speed === 0) return 'text-gray';
      if (speed < 50) return 'text-green';
      if (speed < 80) return 'text-yellow';
      return 'text-red fw-bold';
    },
    nowTime() {
      return new Date().toLocaleTimeString('id-ID', { hour12: false });
    },
    addLog(msg, type = 'INFO') {
      this.logs.push({ time: this.nowTime(), type, msg });
      this.$nextTick(() => {
        const box = this.$refs.logBox;
        if (box) box.scrollTop = box.scrollHeight;
      });
    },
    startSync() {
      if(this.isSyncing) return;
      this.isSyncing = true;
      this.showResults = false;
      this.selectedRow = null;
      this.logs = [];
      this.tableData = [];

      const targetData = this.selectedArmada === 'all' 
        ? [...DUMMY_ARMADA] 
        : DUMMY_ARMADA.filter(a => a.id === this.selectedArmada);

      const steps = [
        () => this.addLog(`Menginisiasi koneksi ke server Akumau Web...`, 'SYSTEM'),
        () => this.addLog(`Autentikasi API dengan kredensial Wahana... OK`, 'SUCCESS'),
        () => this.addLog(`Menarik data dari periode ${this.batchFrom} s/d ${this.batchTo}...`, 'INFO'),
        () => this.addLog(`Ditemukan ${targetData.length} records armada...`, 'INFO'),
        () => this.addLog(`Memproses integrasi ke tabel ENTBT...`, 'WARNING'),
      ];

      // Add dynamic DB steps
      targetData.forEach((d, i) => {
        steps.push(() => this.addLog(`REPLACE INTO ENTBT SET ATRBTNO='${d.plate}' -> SUCCESS`, 'DB'));
      });

      steps.push(() => {
        this.addLog(`Sinkronisasi selesai! Data berhasil disimpan.`, 'SUCCESS');
        this.isSyncing = false;
        
        // Finalize
        const timestamp = new Date().toLocaleString('id-ID');
        this.tableData = targetData.map(d => ({ ...d, updated: timestamp }));
        localStorage.setItem('akumau_tableData', JSON.stringify(this.tableData));
        
        this.showResults = true;
        this.showToast = true;
        setTimeout(() => { this.showToast = false; }, 3000);
      });

      // Execute steps with delay
      let i = 0;
      const runStep = () => {
        if (i < steps.length) {
          steps[i]();
          i++;
          setTimeout(runStep, 400 + Math.random() * 300);
        }
      };
      
      if(this.showHistory) {
        setTimeout(runStep, 100);
      } else {
        // Fast sync if history closed
        setTimeout(() => {
          while(i < steps.length) { steps[i](); i++; }
        }, 1500);
      }
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Fira+Code:wght@400;600&display=swap');

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background-color: #f4f6f9;
  transition: background-color 0.3s ease;
  font-family: 'Inter', sans-serif;
  color: #333;
}

.page-container {
  min-height: 100vh;
  padding: 40px 20px;
  display: flex;
  justify-content: center;
}

/* Dark Theme Support */
.page-container.dark-theme {
  background-color: #0b1120;
}
.page-container.dark-theme .main-title { color: #f8fafc; }
.page-container.dark-theme .data-section { background-color: #1e293b; border-color: #334155; }
.page-container.dark-theme .section-title h3 { color: #f8fafc; }
.page-container.dark-theme .armada-table th { background-color: #0f172a; color: #94a3b8; border-color: #334155; }
.page-container.dark-theme .armada-table td { border-color: #334155; color: #cbd5e1; }
.page-container.dark-theme .armada-table tr:hover { background-color: #334155; }
.page-container.dark-theme .telemetry-card { background-color: #0f172a; border-color: #facc15; }
.page-container.dark-theme .tele-item { background-color: #1e293b; }
.page-container.dark-theme .tele-item label { color: #94a3b8; }
.page-container.dark-theme .tele-item .val { color: #f8fafc; }

.presentation-wrapper {
  width: 100%;
  max-width: 900px;
}

.slide-header { margin-bottom: 40px; text-align: center; }
.phase-badge {
  background-color: #172b4d; color: #fff;
  display: inline-block; padding: 6px 16px; border-radius: 20px;
  font-size: 13px; font-weight: 800; letter-spacing: 0.5px; margin-bottom: 16px;
}
.main-title { color: #172b4d; font-size: 48px; font-weight: 900; line-height: 1.1; letter-spacing: -1px; transition: color 0.3s; }
.highlight-text { color: #ffaa00; }

/* The Widget */
.widget-container {
  background-color: #132238;
  border-radius: 12px; padding: 24px 32px 32px 32px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.15), 0 5px 15px rgba(0,0,0,0.05);
  position: relative; overflow: hidden; z-index: 10;
}
.theme-toggle {
  position: absolute; top: 16px; right: 16px; width: 32px; height: 32px;
  background-color: #f4f5f7; border-radius: 6px; display: flex;
  justify-content: center; align-items: center; color: #ffaa00; cursor: pointer; transition: 0.2s;
}
.theme-toggle:hover { background-color: #fff; }
.theme-toggle svg { width: 18px; height: 18px; }

.widget-header { margin-bottom: 24px; }
.widget-header h2 { color: #fff; font-size: 16px; font-weight: 800; letter-spacing: 1px; margin-bottom: 4px; }
.widget-header p { color: #7a8b9e; font-size: 13px; font-weight: 600; }

.controls-row { display: flex; gap: 12px; margin-bottom: 16px; flex-wrap: wrap; }
.input-box { background-color: #21324a; border-radius: 8px; height: 48px; display: flex; align-items: center; padding: 0 16px; position: relative; }
.date-box { flex: 1; min-width: 130px; }
.select-box { flex: 2; min-width: 200px; }
.input-box input, .input-box select {
  background: transparent; border: none; color: #a0aec0; font-size: 13px; font-weight: 600; width: 100%; outline: none; appearance: none; cursor: pointer;
}
.input-icon { width: 16px; height: 16px; color: #a0aec0; position: absolute; right: 16px; pointer-events: none; }

.sync-button {
  background-color: #facc15; color: #132238; border: none; border-radius: 8px; height: 48px; padding: 0 32px;
  font-size: 13px; font-weight: 800; letter-spacing: 0.5px; cursor: pointer; transition: all 0.2s;
  display: flex; align-items: center; justify-content: center; min-width: 160px;
}
.sync-button:hover:not(.is-loading) { background-color: #fde047; transform: translateY(-1px); }
.sync-button:disabled { opacity: 0.7; cursor: not-allowed; }
.spinner { width: 20px; height: 20px; animation: spin 1s linear infinite; color: #132238; }

.widget-footer { display: flex; justify-content: center; margin-top: 20px; }
.checkbox-label { display: flex; align-items: center; gap: 10px; color: #7a8b9e; font-size: 11px; font-weight: 700; letter-spacing: 0.5px; cursor: pointer; }
.checkbox-label input { display: none; }
.custom-checkbox { width: 16px; height: 16px; background-color: #21324a; border: 1px solid #324765; border-radius: 4px; display: inline-block; position: relative; }
.checkbox-label input:checked + .custom-checkbox::after {
  content: ''; position: absolute; left: 5px; top: 2px; width: 4px; height: 8px; border: solid #fff; border-width: 0 2px 2px 0; transform: rotate(45deg);
}

/* Results Area */
.results-container { margin-top: 20px; display: flex; flex-direction: column; gap: 20px; }

/* Terminal Log */
.terminal-log {
  background-color: #050b14; border-radius: 12px; border: 1px solid #1e293b; overflow: hidden;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}
.term-header {
  display: flex; justify-content: space-between; align-items: center; padding: 10px 16px; background-color: #0f172a; border-bottom: 1px solid #1e293b;
}
.term-dots { display: flex; align-items: center; gap: 6px; }
.tdot { width: 10px; height: 10px; border-radius: 50%; }
.tdot.r { background: #ef4444; } .tdot.y { background: #eab308; } .tdot.g { background: #22c55e; }
.term-name { margin-left: 8px; color: #64748b; font-size: 11px; font-family: 'Fira Code', monospace; }
.term-status { font-size: 10px; font-family: 'Fira Code', monospace; color: #64748b; }
.term-status.active { color: #22c55e; }
.term-body {
  padding: 16px; height: 200px; overflow-y: auto; font-family: 'Fira Code', monospace; font-size: 12px; line-height: 1.6;
}
.term-body::-webkit-scrollbar { width: 6px; }
.term-body::-webkit-scrollbar-thumb { background: #334155; border-radius: 4px; }
.log-line { display: flex; gap: 10px; margin-bottom: 4px; }
.log-time { color: #64748b; }
.log-type { width: 70px; font-weight: 600; }
.log-type.INFO { color: #38bdf8; }
.log-type.SYSTEM { color: #818cf8; }
.log-type.SUCCESS { color: #4ade80; }
.log-type.WARNING { color: #facc15; }
.log-type.DB { color: #c084fc; }
.log-msg { color: #cbd5e1; }
.log-msg.SUCCESS { color: #4ade80; }
.log-msg.WARNING { color: #facc15; }

/* Data Section */
.data-section {
  background-color: #fff; border-radius: 12px; border: 1px solid #e2e8f0; padding: 24px;
  box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05); transition: 0.3s;
}
.section-title { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
.section-title h3 { font-size: 16px; font-weight: 700; color: #1e293b; }
.stats-badges { display: flex; gap: 8px; }
.badge { padding: 4px 10px; border-radius: 12px; font-size: 11px; font-weight: 700; }
.badge.blue { background-color: #e0f2fe; color: #0369a1; }
.badge.green { background-color: #dcfce7; color: #15803d; }

.table-wrapper { overflow-x: auto; border-radius: 8px; border: 1px solid #e2e8f0; }
.armada-table { width: 100%; border-collapse: collapse; text-align: left; font-size: 13px; }
.armada-table th { background-color: #f8fafc; padding: 12px 16px; font-weight: 600; color: #64748b; border-bottom: 1px solid #e2e8f0; white-space: nowrap; }
.armada-table td { padding: 12px 16px; border-bottom: 1px solid #e2e8f0; vertical-align: middle; white-space: nowrap; }
.armada-table tr { cursor: pointer; transition: 0.15s; }
.armada-table tr:hover { background-color: #f1f5f9; }
.armada-table tr.active-row { background-color: rgba(250,204,21,0.1); }

/* Typography utilities */
.fw-bold { font-weight: 600; }
.font-mono { font-family: 'Fira Code', monospace; }
.text-sm { font-size: 12px; }
.text-xs { font-size: 11px; }
.text-gray { color: #64748b; }
.text-green { color: #16a34a; }
.text-yellow { color: #d97706; }
.text-red { color: #dc2626; }
.bg-green { background-color: #22c55e; }
.bg-red { background-color: #ef4444; }

.status-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; margin-right: 6px; }

/* Telemetry Detail Card */
.telemetry-card {
  margin-top: 20px; background-color: #f8fafc; border: 1px solid #facc15; border-radius: 8px; padding: 16px;
  box-shadow: 0 10px 15px -3px rgba(250,204,21,0.1);
}
.tele-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; border-bottom: 1px solid #e2e8f0; padding-bottom: 12px; }
.tele-header h4 { font-size: 14px; font-weight: 700; color: #1e293b; display: flex; align-items: center; gap: 8px; }
.tele-header h4::before { content: ''; display: inline-block; width: 8px; height: 8px; background-color: #facc15; border-radius: 50%; }
.btn-close { background: transparent; border: none; font-size: 16px; cursor: pointer; color: #64748b; transition: 0.2s; }
.btn-close:hover { color: #ef4444; }
.tele-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 12px; }
.tele-item { background: #fff; padding: 12px; border-radius: 6px; border: 1px solid #e2e8f0; }
.tele-item label { display: block; font-size: 10px; text-transform: uppercase; color: #64748b; font-weight: 700; margin-bottom: 4px; }
.tele-item .val { font-size: 14px; font-weight: 600; color: #0f172a; }
.map-link { color: #3b82f6; text-decoration: none; font-size: 12px; font-weight: 600; }
.map-link:hover { text-decoration: underline; }

/* Helpers */
.blink { animation: blink 1s step-end infinite; }
@keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }
@keyframes spin { 100% { transform: rotate(360deg); } }

/* Toast Message */
.toast-message {
  position: fixed; bottom: 32px; left: 50%; transform: translateX(-50%) translateY(100px);
  background-color: #10b981; color: white; padding: 12px 24px; border-radius: 8px;
  font-weight: 600; font-size: 14px; opacity: 0; transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  box-shadow: 0 10px 20px rgba(16, 185, 129, 0.2); z-index: 1000;
}
.toast-message.show { transform: translateX(-50%) translateY(0); opacity: 1; }

/* Vue Transitions */
.slide-fade-enter-active { transition: all 0.4s ease-out; }
.slide-fade-leave-active { transition: all 0.3s cubic-bezier(1, 0.5, 0.8, 1); }
.slide-fade-enter-from, .slide-fade-leave-to { transform: translateY(-15px); opacity: 0; }

@media (max-width: 768px) {
  .controls-row { flex-direction: column; }
  .sync-button { width: 100%; }
}
</style>
