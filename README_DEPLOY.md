# Satıyorum Sattım - Deploy Hazır Paket

## Render ile yükleme
1. Bu klasörü GitHub reposuna yükle.
2. Render > New > Web Service seç.
3. Repo'yu bağla.
4. Build Command:
   ```bash
   pip install -r requirements.txt
   ```
5. Start Command:
   ```bash
   gunicorn app:app
   ```
6. Environment Variables bölümüne şunları ekle:
   - SECRET_KEY
   - ADMIN_EMAIL
   - ADMIN_PASSWORD
   - ADMIN_NAME

## Railway ile yükleme
1. Railway > New Project > Deploy from GitHub Repo.
2. Repo'yu seç.
3. Variables kısmına yukarıdaki environment değişkenlerini ekle.
4. Start command gerekirse:
   ```bash
   gunicorn app:app
   ```

## Database notu
- Paket SQLite ile de açılır.
- Kalıcı veritabanı için Render/Railway PostgreSQL ekleyip DATABASE_URL değişkenini tanımla.
- DATABASE_URL `postgres://` gelirse uygulama otomatik `postgresql://` formatına çevirir.
