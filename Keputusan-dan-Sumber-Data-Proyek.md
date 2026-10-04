## Scope
- Cakupan wilayah: seluruh Indonesia, sampai level kabupaten (bukan kecamatan)
- Fokus sektor: pertanian saja (bukan peternakan/perikanan) untuk MVP
- Alasan: mendukung program Swasembada Pangan, fokus sempit lebih realistis untuk 3 minggu

## Sumber Data
- FAPAR anomaly: HDX (data.humdata.org), format GeoTIFF, rentang dipakai Jan 2021 - Sep 2026
- Batas wilayah (GeoJSON): github.com/ardian28/GeoJson-Indonesia-38-Provinsi
  - Provinsi: folder /Provinsi (field: KODE_PROV, PROVINSI)
  - Kabupaten: folder /Kabupaten (field: perlu dicek ulang)
- Join key antar data: gunakan KODE_PROV/KODE_KAB, bukan nama teks (menghindari beda ejaan)

## Catatan Teknis
- FAPAR dalam format raster (.tif) → perlu zonal statistics (rasterstats) untuk dapat 1 nilai per kabupaten