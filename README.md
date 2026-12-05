# Dzxly Card API

Server kecil yang menggambar profile card sesuai stats pengguna (level, XP, peringkat, nama, foto).

## Deploy (Vercel, gratis)
1. Buat repo GitHub baru, upload isi folder ini (api/, fonts/, requirements.txt, vercel.json).
2. vercel.com → Add New Project → pilih repo → Deploy.
3. Tes di browser: https://NAMA-PROJECT.vercel.app/api/card?nama=Dzxly&lvl=12&xp=7000&rank=3&total=40&cmds=210
4. Di dzxly-ai-v1_16_0.json, ganti `GANTI-NAMA-PROJECT.vercel.app` dengan domain project kamu.

Parameter: nama, lvl, xp, rank, total, cmds, pp (URL foto WhatsApp, opsional).
