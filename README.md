# sisteminformasisman8semarang
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sistem Informasi SMAN 8 Semarang</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            navy: {
              50: '#f0f4f9',
              100: '#dbe4f0',
              200: '#bccce2',
              300: '#8fa9ce',
              400: '#5c7fb4',
              500: '#3b5f99',
              600: '#2b497d',
              700: '#233b66',
              800: '#1e3256',
              900: '#14223d',
              950: '#0c1527',
            },
            gold: {
              50: '#fefce8',
              100: '#fef9c3',
              200: '#fef08a',
              300: '#fde047',
              400: '#facc15',
              500: '#eab308',
              600: '#ca8a04',
              700: '#a16207',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Gaya cetak khusus untuk Surat Online */
    @media print {
      body * {
        visibility: hidden;
      }
      #print-area, #print-area * {
        visibility: visible;
      }
      #print-area {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        padding: 20px;
        background: white !important;
        color: black !important;
        box-shadow: none !important;
      }
      .no-print {
        display: none !important;
      }
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }

    function handleAdminSaveUser(e, userId) {
      e.preventDefault();
      const fullName = document.getElementById('au-name').value.trim();
      const role = document.getElementById('au-role').value;
      const identityNumber = document.getElementById('au-ident').value.trim();
      const classOrUnit = document.getElementById('au-class').value.trim();
      const username = document.getElementById('au-user').value.trim();
      const password = document.getElementById('au-pass').value;

      if (userId) {
        const idx = db.users.findIndex(u => u.id === userId);
        if (idx !== -1) {
          db.users[idx] = { ...db.users[idx], fullName, role, identityNumber, classOrUnit, username, password };
        }
        showToast('Data akun pengguna diperbarui.', 'success');
      } else {
        db.users.push({
          id: generateId('USR'),
          fullName,
          role,
          identityNumber,
          classOrUnit,
          username,
          password,
          createdAt: new Date().toISOString()
        });
        showToast('Akun pengguna baru berhasil ditambahkan.', 'success');
      }

      saveDatabase();
      closeCustomModal();
      renderCurrentRoute();
    }

    function deleteUserAccount(userId) {
      confirmAction({
        title: 'Hapus Akun Pengguna',
        message: 'Pengguna ini tidak akan bisa login lagi setelah akunnya dihapus. Lanjutkan?',
        confirmText: 'Hapus Akun',
        onConfirm: () => {
          db.users = db.users.filter(u => u.id !== userId);
          saveDatabase();
          showToast('Akun pengguna dihapus.', 'info');
          renderCurrentRoute();
        }
      });
    }

    // Pengaturan Admin & Backup JSON
    function handleUpdateAdminCredentials(e) {
      e.preventDefault();
      db.adminAccount = {
        ...db.adminAccount,
        fullName: document.getElementById('adm-set-name').value.trim(),
        username: document.getElementById('adm-set-user').value.trim(),
        password: document.getElementById('adm-set-pass').value,
        recoveryKey: document.getElementById('adm-set-key').value.trim()
      };
      saveDatabase();
      renderAuthHeader();
      showToast('Kredensial & Master Recovery Key Admin berhasil disimpan.', 'success');
    }

    function exportDatabaseJSON() {
      const dataStr = 'data:text/json;charset=utf-8,' + encodeURIComponent(JSON.stringify(db, null, 2));
      const dlAnchor = document.createElement('a');
      dlAnchor.setAttribute('href', dataStr);
      dlAnchor.setAttribute('download', `backup_sman8_semarang_${new Date().toISOString().slice(0, 10)}.json`);
      document.body.appendChild(dlAnchor);
      dlAnchor.click();
      dlAnchor.remove();
      showToast('File backup database berhasil diunduh.', 'success');
    }

    function importDatabaseJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        try {
          const imported = JSON.parse(e.target.result);
          if (!imported || typeof imported !== 'object' || !imported.schoolProfile) {
            throw new Error('Format JSON tidak valid.');
          }
          db = {
            ...JSON.parse(JSON.stringify(defaultDatabase)),
            ...imported
          };
          saveDatabase();
          showToast('Database berhasil dipulihkan dari file backup!', 'success');
          renderCurrentRoute();
        } catch (err) {
          showToast('Gagal memulihkan file JSON: ' + err.message, 'error');
        }
      };
      reader.readAsText(file);
    }

    function factoryResetDatabase() {
      confirmAction({
        title: 'Reset Total Aplikasi',
        message: 'PERINGATAN: Seluruh data (akun admin, pengguna, laporan Resoltatif Line, format surat, dan informasi sekolah) akan dihapus permanen hingga bersih. Lanjutkan?',
        confirmText: 'Ya, Kosongkan Semua Data',
        onConfirm: () => {
          localStorage.removeItem(STORAGE_KEY);
          sessionStorage.removeItem(STORAGE_KEY + '_session');
          db = JSON.parse(JSON.stringify(defaultDatabase));
          currentSession = null;
          syncBrandUI();
          renderAuthHeader();
          showToast('Aplikasi telah direset ke kondisi awal yang bersih.', 'info');
          navigate('home');
        }
      });
    }

    // =========================================================================
    // 11. INITIALIZATION ON WINDOW LOAD
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      document.getElementById('current-year').textContent = new Date().getFullYear();
      syncBrandUI();
      renderAuthHeader();
      navigate('home');
    });
  </script>
</body>
</html>
