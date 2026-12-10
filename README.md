  <footer class="h-24 bg-[#060911] border-t border-slate-800 px-6 flex items-center justify-between">
    <div class="flex items-center gap-3 w-1/3">
      <div id="playerCover" class="w-12 h-12 rounded-lg bg-slate-800 flex items-center justify-center text-xl">🎵</div>
      <div class="truncate">
        <h4 id="playerTitle" class="text-sm font-bold text-white truncate">Wähle einen Track</h4>
        <p id="playerArtist" class="text-xs text-slate-400 truncate">AI World Player</p>
      </div>
    </div>
    <div class="flex flex-col items-center w-1/3">
      <div class="flex items-center gap-4 mb-1">
        <button onclick="prevTrack()" class="text-slate-400 hover:text-white">⏮</button>
        <button id="playPauseBtn" onclick="togglePlay()" class="w-9 h-9 rounded-full bg-cyan-400 text-slate-950 font-bold">▶</button>
        <button onclick="nextTrack()" class="text-slate-400 hover:text-white">⏭</button>
      </div>
      <div class="w-full flex items-center gap-2 text-[11px] text-slate-400">
        <span id="currentTime">0:00</span>
        <input type="range" id="progressBar" value="0" min="0" max="100" oninput="seekAudio()" class="w-full" />
        <span id="durationTime">0:00</span>
      </div>
    </div>
    <div class="hidden sm:flex items-center justify-end gap-2 w-1/3">
      <span class="text-xs">🔊</span>
      <input type="range" id="volumeBar" min="0" max="1" step="0.05" value="0.8" oninput="changeVolume()" class="w-24" />
    </div>
    <audio id="audioPlayer"></audio>
  </footer>

  <div id="uploadModal" class="fixed inset-0 bg-black/80 hidden items-center justify-center z-50 p-4">
    <div class="bg-[#0e1525] border border-slate-700 rounded-2xl max-w-md w-full p-6">
      <div class="flex justify-between mb-4">
        <h3 class="text-lg font-bold text-white">Song auf <span class="text-cyan-400">AI World</span> hochladen</h3>
        <button onclick="toggleUploadModal()" class="text-slate-400 text-xl">&times;</button>
      </div>
      <form onsubmit="addNewTrack(event)" class="space-y-3">
        <input type="text" id="newTitle" required placeholder="Songtitel" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white" />
        <input type="text" id="newArtist" required placeholder="Künstlername (z. B. Nordherz Music)" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white" />
        <div class="grid grid-cols-2 gap-2">
          <select id="newType" class="bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white">
            <option value="Hybrid">🎛️ Hybrid-Musik</option>
            <option value="Pure KI">🤖 Pure KI</option>
          </select>
          <input type="text" id="newGenre" required placeholder="Genre" class="bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white" />
        </div>
        <input type="file" id="newAudioFile" accept="audio/*" class="w-full text-xs text-slate-400" />
        <label class="flex items-center gap-2 text-xs text-slate-400">
          <input type="checkbox" required class="accent-cyan-400" /> Ich besitze die Rechte an diesem Track.
        </label>
        <button type="submit" class="w-full py-2.5 rounded-xl bg-cyan-400 text-slate-950 font-bold text-sm">Veröffentlichen</button>
      </form>
    </div>
  </div>

  <script>
    let tracks = [
      { id: 1, title: "Feel like Home", artist: "Nordherz Music", type: "Hybrid", genre: "Emotional Pop", emoji: "🏠", color: "from-cyan-500 to-blue-700", audioUrl: "https://soundhelix.com" },
      { id: 2, title: "Sturm aus dem Norden", artist: "Nordherz Music", type: "Hybrid", genre: "Nordic Battle Rap", emoji: "⚔️", color: "from-slate-700 to-cyan-900", audioUrl: "https://soundhelix.com" },
      { id: 3, title: "Süßes Gift, leere Hülle", artist: "Karnoxx", type: "Pure KI", genre: "Street Dubstep", emoji: "🔥", color: "from-blue-600 to-indigo-900", audioUrl: "https://soundhelix.com" },
      { id: 4, title: "Gut Feeling (Dubstep Edit)", artist: "Nordherz Music", type: "Hybrid", genre: "Melodic Dubstep", emoji: "🌊", color: "from-teal-500 to-cyan-800", audioUrl: "https://soundhelix.com" }
    ];
    let currentFilter = 'all', currentTrackIndex = -1;
    const audio = document.getElementById('audioPlayer');

    function setFilter(f) {
      currentFilter = f;
      document.querySelectorAll('.filter-btn').forEach(b => {
        b.className = b.dataset.filter === f ? 'filter-btn px-4 py-1.5 rounded-full text-xs font-bold bg-cyan-400 text-slate-950' : 'filter-btn px-4 py-1.5 rounded-full text-xs font-bold bg-slate-800 text-slate-300';
      });
      renderTracks();
    }

    function renderTracks() {
      const grid = document.getElementById('trackGrid');
      const q = document.getElementById('searchInput').value.toLowerCase();
      const filtered = tracks.filter(t => (currentFilter === 'all' || t.type === currentFilter) && (t.title.toLowerCase().includes(q) || t.artist.toLowerCase().includes(q) || t.genre.toLowerCase().includes(q)));
      document.getElementById('trackCount').innerText = `${filtered.length} Tracks`;
      grid.innerHTML = '';
      filtered.forEach(t => {
        const idx = tracks.findIndex(i => i.id === t.id);
        const card = document.createElement('div');
        card.className = "bg-slate-900/70 hover:bg-slate-800 border border-slate-800 hover:border-cyan-400/50 rounded-2xl p-4 cursor-pointer transition";
        card.onclick = () => playTrack(idx);
        card.innerHTML = `<div class="aspect-square rounded-xl bg-gradient-to-br ${t.color} flex items-center justify-center text-5xl mb-3">${t.emoji}</div><span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-cyan-500/20 text-cyan-300">${t.type}</span> <span class="text-[11px] text-slate-400 ml-1">${t.genre}</span><h4 class="font-bold text-white truncate mt-1">${t.title}</h4><p class="text-xs text-slate-400 truncate">${t.artist}</p>`;
        grid.appendChild(card);
      });
    }

    function playTrack(idx) {
      if (currentTrackIndex === idx) { togglePlay(); return; }
      currentTrackIndex = idx;
      const t = tracks[idx];
      document.getElementById('playerTitle').innerText = t.title;
      document.getElementById('playerArtist').innerText = t.artist;
      document.getElementById('playerCover').innerText = t.emoji;
      audio.src = t.audioUrl;
      audio.play();
      document.getElementById('playPauseBtn').innerText = '⏸';
    }

    function togglePlay() {
      if (currentTrackIndex === -1) { playTrack(0); return; }
      if (audio.paused) { audio.play(); document.getElementById('playPauseBtn').innerText = '⏸'; }
      else { audio.pause(); document.getElementById('playPauseBtn').innerText = '▶'; }
    }

    function nextTrack() { playTrack((currentTrackIndex + 1) % tracks.length); }
    function prevTrack() { playTrack((currentTrackIndex - 1 + tracks.length) % tracks.length); }
    audio.addEventListener('timeupdate', () => {
      if (audio.duration) {
        document.getElementById('progressBar').value = (audio.currentTime / audio.duration) * 100;
        document.getElementById('currentTime').innerText = Math.floor(audio.currentTime / 60) + ':' + ('0' + Math.floor(audio.currentTime % 60)).slice(-2);
        document.getElementById('durationTime').innerText = Math.floor(audio.duration / 60) + ':' + ('0' + Math.floor(audio.duration % 60)).slice(-2);
      }
    });
    function seekAudio() { if (audio.duration) audio.currentTime = (document.getElementById('progressBar').value / 100) * audio.duration; }
    function changeVolume() { audio.volume = document.getElementById('volumeBar').value; }
    function toggleUploadModal() { document.getElementById('uploadModal').classList.toggle('hidden'); document.getElementById('uploadModal').classList.toggle('flex'); }
    function addNewTrack(e) {
      e.preventDefault();
      const f = document.getElementById('newAudioFile');
      const url = (f.files && f.files[0]) ? URL.createObjectURL(f.files[0]) : "https://soundhelix.com";
      tracks.unshift({ id: Date.now(), title: document.getElementById('newTitle').value, artist: document.getElementById('newArtist').value, type: document.getElementById('newType').value, genre: document.getElementById('newGenre').value, emoji: '🎵', color: "from-cyan-400 to-blue-700", audioUrl: url });
      toggleUploadModal(); e.target.reset(); renderTracks(); playTrack(0);
    }
    renderTracks();
  </script>
</body>
</html>
