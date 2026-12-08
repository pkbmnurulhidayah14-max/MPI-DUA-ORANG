[index2.html](https://github.com/user-attachments/files/36015269/index2.html)
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Akademi Penjaga Indera - IPA Paket A (1 & 2 Pemain PID)</title>
  <style>
    /* ==========================================================================
       VARIABEL WARNA, TIPOGRAFI & RESET DASAR
       Didesain kontras tinggi, ramah layar HP maupun Papan Interaktif Digital (PID)
       ========================================================================== */
    :root {
      --bg-page: #f0f7ff;
      --bg-card: #ffffff;
      --bg-subtle: #e6f0fa;
      --primary: #0f52ba;
      --primary-dark: #09367d;
      --primary-light: #dbeafe;
      --p1-color: #0f52ba;
      --p1-light: #eff6ff;
      --p2-color: #0d9488;
      --p2-light: #f0fdfa;
      --secondary: #0d9488;
      --secondary-dark: #0f766e;
      --accent: #d97706;
      --accent-light: #fef3c7;
      --success: #15803d;
      --success-bg: #dcfce7;
      --danger: #b91c1c;
      --danger-bg: #fee2e2;
      --text-main: #0f172a;
      --text-muted: #475569;
      --border: #cbd5e1;
      --shadow-sm: 0 2px 6px rgba(15, 23, 42, 0.08);
      --shadow-md: 0 8px 24px rgba(15, 23, 42, 0.12);
      --radius-md: 12px;
      --radius-lg: 20px;
      --font-sans: system-ui, -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      min-height: 100%;
      background-color: var(--bg-page);
      color: var(--text-main);
      font-family: var(--font-sans);
      font-size: 16px;
      line-height: 1.55;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }

    /* ==========================================================================
       HEADER & NAVIGASI ATAS
       ========================================================================== */
    .app-header {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: #ffffff;
      padding: 12px 16px;
      position: sticky;
      top: 0;
      z-index: 50;
      box-shadow: var(--shadow-sm);
    }

    .header-inner {
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand-box {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-badge {
      background: rgba(255, 255, 255, 0.18);
      border: 1px solid rgba(255, 255, 255, 0.35);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.4px;
      text-transform: uppercase;
    }

    .brand-title {
      font-size: 1.1rem;
      font-weight: 800;
      line-height: 1.2;
    }

    .header-controls {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .score-pill {
      background: #ffffff;
      color: var(--primary-dark);
      padding: 6px 14px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 0.92rem;
      display: flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.15);
    }

    .score-pill.p2 {
      color: var(--secondary-dark);
    }

    .icon-btn {
      min-height: 48px;
      min-width: 48px;
      padding: 8px 14px;
      border-radius: var(--radius-md);
      border: 2px solid rgba(255, 255, 255, 0.4);
      background: rgba(255, 255, 255, 0.15);
      color: #ffffff;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: background 0.15s ease, transform 0.1s ease;
    }

    .icon-btn:hover {
      background: rgba(255, 255, 255, 0.28);
    }

    .icon-btn:active {
      transform: scale(0.97);
    }

    /* ==========================================================================
       KONTAINER UTAMA & KARTU
       ========================================================================== */
    .main-container {
      max-width: 1020px;
      margin: 0 auto;
      padding: 20px 16px 48px;
      transition: max-width 0.25s ease;
    }

    .main-container.wide-pid {
      max-width: 1360px;
    }

    .screen {
      display: none;
      animation: fadeSlide 0.25s ease-out;
    }

    .screen.active {
      display: block;
    }

    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .card {
      background: var(--bg-card);
      border-radius: var(--radius-lg);
      padding: 22px;
      box-shadow: var(--shadow-md);
      border: 1px solid var(--border);
      margin-bottom: 20px;
    }

    @media (min-width: 640px) {
      .card {
        padding: 28px;
      }
    }

    h1 {
      font-size: clamp(1.5rem, 3.5vw, 2.15rem);
      font-weight: 800;
      color: var(--primary-dark);
      line-height: 1.25;
      margin-bottom: 12px;
    }

    h2 {
      font-size: clamp(1.25rem, 2.8vw, 1.65rem);
      font-weight: 800;
      color: var(--primary-dark);
      line-height: 1.3;
      margin-bottom: 10px;
    }

    h3 {
      font-size: 1.1rem;
      font-weight: 700;
      color: var(--text-main);
      margin-bottom: 8px;
    }

    p {
      margin-bottom: 14px;
      color: var(--text-main);
    }

    .text-muted {
      color: var(--text-muted);
    }

    /* ==========================================================================
       TOMBOL STANDAR BESAR (MINIMAL TINGGI 48-52PX UNTUK SENTUHAN / PID)
       ========================================================================== */
    .btn {
      min-height: 52px;
      padding: 12px 20px;
      border-radius: var(--radius-md);
      border: none;
      font-family: inherit;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      text-align: center;
      transition: transform 0.1s ease, background-color 0.15s ease, box-shadow 0.15s ease;
      box-shadow: 0 3px 0 rgba(0, 0, 0, 0.15);
    }

    .btn:active:not(:disabled) {
      transform: translateY(2px);
      box-shadow: none;
    }

    .btn:disabled {
      opacity: 0.55;
      cursor: not-allowed;
      box-shadow: none;
    }

    .btn-primary {
      background-color: var(--primary);
      color: #ffffff;
    }

    .btn-primary:hover:not(:disabled) {
      background-color: var(--primary-dark);
    }

    .btn-secondary {
      background-color: var(--secondary);
      color: #ffffff;
    }

    .btn-secondary:hover:not(:disabled) {
      background-color: var(--secondary-dark);
    }

    .btn-outline {
      background-color: #ffffff;
      color: var(--primary-dark);
      border: 2px solid var(--primary);
      box-shadow: none;
    }

    .btn-outline:hover:not(:disabled) {
      background-color: var(--primary-light);
    }

    .btn-danger-outline {
      background-color: #ffffff;
      color: var(--danger);
      border: 2px solid var(--danger);
      box-shadow: none;
    }

    .btn-danger-outline:hover:not(:disabled) {
      background-color: var(--danger-bg);
    }

    .btn-block {
      width: 100%;
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 20px;
    }

    /* ==========================================================================
       PEMILIHAN MODE MAIN (1 PEMAIN VS 2 PEMAIN PID)
       ========================================================================== */
    .mode-selector-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
      margin: 20px 0;
    }

    @media (min-width: 640px) {
      .mode-selector-grid {
        grid-template-columns: 1fr 1fr;
      }
    }

    .mode-card {
      border: 3px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 18px;
      background: #ffffff;
      cursor: pointer;
      text-align: left;
      transition: all 0.15s ease;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .mode-card:hover {
      border-color: var(--primary);
      background: var(--bg-page);
    }

    .mode-card.selected {
      border-color: var(--primary);
      background: var(--primary-light);
      box-shadow: 0 0 0 3px rgba(15, 82, 186, 0.2);
    }

    .mode-card-title {
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--primary-dark);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    /* ==========================================================================
       ILUSTRASI 5 PANCAINDRA INLINE SVG
       ========================================================================== */
    .senses-showcase {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 10px;
      margin: 18px 0;
    }

    @media (max-width: 600px) {
      .senses-showcase {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .sense-chip {
      background: var(--bg-subtle);
      border: 2px solid #bfdbfe;
      border-radius: var(--radius-md);
      padding: 10px 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      gap: 6px;
    }

    .sense-chip svg {
      width: 44px;
      height: 44px;
    }

    .sense-chip span {
      font-weight: 700;
      font-size: 0.88rem;
      color: var(--primary-dark);
    }

    /* ==========================================================================
       FORM INPUT IDENTITAS OPSIONAL
       ========================================================================== */
    .form-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
      margin: 16px 0;
      background: var(--bg-subtle);
      padding: 18px;
      border-radius: var(--radius-md);
      border: 1px solid #bfdbfe;
    }

    @media (min-width: 640px) {
      .form-grid.cols-2 {
        grid-template-columns: 1fr 1fr;
      }
      .form-grid.cols-3 {
        grid-template-columns: 1fr 1fr 1fr;
      }
    }

    .form-group label {
      display: block;
      font-weight: 700;
      margin-bottom: 6px;
      color: var(--primary-dark);
      font-size: 0.92rem;
    }

    .form-control {
      width: 100%;
      min-height: 48px;
      padding: 10px 14px;
      border-radius: 10px;
      border: 2px solid var(--border);
      font-size: 1rem;
      font-family: inherit;
      background: #ffffff;
      color: var(--text-main);
    }

    .form-control:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(15, 82, 186, 0.2);
    }

    /* ==========================================================================
       TUJUAN & PETUNJUK
       ========================================================================== */
    .goal-box {
      background: #ecfdf5;
      border-left: 6px solid var(--secondary);
      padding: 16px 18px;
      border-radius: 12px;
      margin-bottom: 20px;
    }

    .guide-list {
      list-style: none;
      display: grid;
      gap: 12px;
      margin: 16px 0;
    }

    .guide-item {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      background: var(--bg-page);
      padding: 14px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border);
    }

    .guide-num {
      min-width: 34px;
      height: 34px;
      border-radius: 50%;
      background: var(--primary);
      color: #ffffff;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    /* ==========================================================================
       HUB MENU MISI & PROGRES
       ========================================================================== */
    .progress-panel {
      background: var(--bg-subtle);
      border: 1px solid #bfdbfe;
      border-radius: var(--radius-md);
      padding: 16px;
      margin-bottom: 22px;
    }

    .progress-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-weight: 700;
      margin-bottom: 8px;
      flex-wrap: wrap;
      gap: 8px;
    }

    .progress-bar-bg {
      width: 100%;
      height: 16px;
      background: #cbd5e1;
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-bar-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--secondary), var(--primary));
      border-radius: 999px;
      transition: width 0.4s ease;
    }

    .mission-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
    }

    @media (min-width: 768px) {
      .mission-grid {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .mission-card {
      border: 2px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 20px;
      background: #ffffff;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 16px;
      transition: border-color 0.2s ease;
    }

    .mission-card.completed {
      border-color: var(--success);
      background: #f6fef9;
    }

    .mission-tag {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 800;
      background: var(--primary-light);
      color: var(--primary-dark);
      margin-bottom: 8px;
    }

    .mission-card.completed .mission-tag {
      background: var(--success-bg);
      color: var(--success);
    }

    .mission-meta {
      font-size: 0.9rem;
      color: var(--text-muted);
      font-weight: 600;
    }

    /* ==========================================================================
       AREA SOAL & SPLIT-SCREEN 2 PEMAIN (PID)
       ========================================================================== */
    .practice-banner {
      background: var(--accent-light);
      border: 2px solid var(--accent);
      color: #78350f;
      padding: 12px 16px;
      border-radius: var(--radius-md);
      font-weight: 700;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .question-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid var(--bg-subtle);
      padding-bottom: 12px;
      margin-bottom: 16px;
      flex-wrap: wrap;
      gap: 8px;
    }

    .q-counter {
      font-weight: 800;
      color: var(--primary);
      font-size: 1.05rem;
    }

    .q-visual-box {
      background: var(--bg-page);
      border: 2px solid #dbeafe;
      border-radius: var(--radius-md);
      padding: 14px 16px;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 16px;
      flex-wrap: wrap;
    }

    .q-visual-box svg {
      width: 68px;
      height: 68px;
      flex-shrink: 0;
    }

    .q-prompt {
      font-size: 1.12rem;
      font-weight: 700;
      color: var(--text-main);
      margin-bottom: 16px;
    }

    /* Grid Split-Screen untuk Mode 2 Pemain */
    .dual-board-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 18px;
    }

    @media (min-width: 860px) {
      .dual-board-grid {
        grid-template-columns: 1fr 1fr;
        gap: 20px;
      }
    }

    .player-zone {
      border-radius: var(--radius-lg);
      padding: 16px;
      border: 3px solid var(--border);
      background: #ffffff;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .player-zone.p1-zone {
      border-color: var(--p1-color);
      background: linear-gradient(180deg, var(--p1-light) 0%, #ffffff 90px);
    }

    .player-zone.p2-zone {
      border-color: var(--p2-color);
      background: linear-gradient(180deg, var(--p2-light) 0%, #ffffff 90px);
    }

    .player-zone-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
      padding-bottom: 10px;
      border-bottom: 2px dashed rgba(15, 23, 42, 0.12);
      gap: 8px;
    }

    .player-badge {
      font-weight: 800;
      font-size: 1rem;
      padding: 5px 12px;
      border-radius: 999px;
      color: #ffffff;
    }

    .p1-badge { background: var(--p1-color); }
    .p2-badge { background: var(--p2-color); }

    .player-lock-status {
      font-size: 0.86rem;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 8px;
      background: #f1f5f9;
      color: var(--text-muted);
    }

    .player-lock-status.locked {
      background: #fef3c7;
      color: #92400e;
    }

    /* Misi 1: Pilihan Ganda */
    .options-list {
      display: grid;
      gap: 10px;
    }

    .option-btn {
      width: 100%;
      min-height: 54px;
      padding: 12px 14px;
      text-align: left;
      background: #ffffff;
      border: 2px solid var(--border);
      border-radius: var(--radius-md);
      font-size: 0.96rem;
      font-family: inherit;
      font-weight: 600;
      color: var(--text-main);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 12px;
      transition: all 0.12s ease;
    }

    .option-btn:hover:not(:disabled) {
      border-color: var(--primary);
      background: var(--bg-page);
    }

    .option-btn.selected {
      border-color: var(--primary);
      background: var(--primary-light);
      box-shadow: 0 0 0 2px rgba(15, 82, 186, 0.25);
    }

    .p2-zone .option-btn.selected {
      border-color: var(--p2-color);
      background: #ccfbf1;
      box-shadow: 0 0 0 2px rgba(13, 148, 136, 0.25);
    }

    .option-btn.correct {
      border-color: var(--success) !important;
      background: var(--success-bg) !important;
      color: #052e16 !important;
    }

    .option-btn.wrong {
      border-color: var(--danger) !important;
      background: var(--danger-bg) !important;
      color: #450a0a !important;
    }

    .option-letter {
      min-width: 32px;
      height: 32px;
      border-radius: 8px;
      background: var(--bg-subtle);
      color: var(--primary-dark);
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    /* Misi 2: Menjodohkan Klik-Pasang */
    .matching-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
    }

    @media (min-width: 600px) {
      .single-player-wrap .matching-grid {
        grid-template-columns: 1fr 1fr;
      }
    }

    .match-col {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .match-col-title {
      font-size: 0.82rem;
      font-weight: 800;
      text-transform: uppercase;
      color: var(--text-muted);
      letter-spacing: 0.4px;
    }

    .match-item {
      min-height: 54px;
      padding: 10px 12px;
      border-radius: var(--radius-md);
      border: 2px solid var(--border);
      background: #ffffff;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 600;
      text-align: left;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      transition: all 0.12s ease;
    }

    .match-item:hover:not(:disabled) {
      border-color: var(--primary);
      background: var(--bg-page);
    }

    .match-item.active-select {
      border-color: var(--accent);
      background: var(--accent-light);
      box-shadow: 0 0 0 3px rgba(217, 119, 6, 0.25);
    }

    .match-item.paired {
      border-color: var(--primary);
      background: var(--primary-light);
    }

    .match-item.pair-correct {
      border-color: var(--success) !important;
      background: var(--success-bg) !important;
    }

    .match-item.pair-wrong {
      border-color: var(--danger) !important;
      background: var(--danger-bg) !important;
    }

    .pair-badge {
      background: var(--primary);
      color: #ffffff;
      font-size: 0.74rem;
      font-weight: 800;
      padding: 3px 7px;
      border-radius: 6px;
      flex-shrink: 0;
    }

    /* Misi 3: Mengurutkan Langkah */
    .order-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .order-row {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #ffffff;
      border: 2px solid var(--border);
      border-radius: var(--radius-md);
      padding: 8px 10px;
    }

    .order-row.order-correct {
      border-color: var(--success);
      background: var(--success-bg);
    }

    .order-row.order-wrong {
      border-color: var(--danger);
      background: var(--danger-bg);
    }

    .order-num {
      min-width: 30px;
      height: 30px;
      border-radius: 50%;
      background: var(--primary);
      color: #ffffff;
      font-weight: 800;
      font-size: 0.9rem;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .order-text {
      flex: 1;
      font-weight: 600;
      font-size: 0.92rem;
    }

    .order-controls {
      display: flex;
      gap: 5px;
    }

    .move-btn {
      min-width: 44px;
      min-height: 44px;
      border-radius: 9px;
      border: 2px solid var(--primary);
      background: var(--primary-light);
      color: var(--primary-dark);
      font-weight: 800;
      font-size: 1rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .move-btn:disabled {
      opacity: 0.35;
      cursor: not-allowed;
      border-color: var(--border);
      background: #f1f5f9;
      color: var(--text-muted);
    }

    /* ==========================================================================
       UMPAN BALIK JAWABAN (FEEDBACK PANEL)
       ========================================================================== */
    .feedback-panel {
      margin-top: 18px;
      padding: 18px;
      border-radius: var(--radius-md);
      border: 2px solid transparent;
      display: none;
    }

    .feedback-panel.show {
      display: block;
      animation: fadeSlide 0.2s ease;
    }

    .feedback-panel.is-correct {
      background: var(--success-bg);
      border-color: var(--success);
      color: #052e16;
    }

    .feedback-panel.is-wrong {
      background: var(--danger-bg);
      border-color: var(--danger);
      color: #450a0a;
    }

    .feedback-panel.is-mixed {
      background: #eff6ff;
      border-color: var(--primary);
      color: var(--text-main);
    }

    .feedback-title {
      font-size: 1.08rem;
      font-weight: 800;
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    /* ==========================================================================
       HALAMAN HASIL AKHIR & PIAGAM PENGHARGAAN
       ========================================================================== */
    .score-hero-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
      margin-bottom: 24px;
    }

    .score-hero-grid.dual {
      grid-template-columns: 1fr;
    }

    @media (min-width: 700px) {
      .score-hero-grid.dual {
        grid-template-columns: 1fr 1fr;
      }
    }

    .score-hero {
      text-align: center;
      background: linear-gradient(135deg, var(--primary-light) 0%, #e0f2fe 100%);
      border: 2px solid #93c5fd;
      border-radius: var(--radius-lg);
      padding: 22px 16px;
    }

    .score-hero.p2-hero {
      background: linear-gradient(135deg, #ccfbf1 0%, #ecfdf5 100%);
      border-color: #5eead4;
    }

    .big-score {
      font-size: clamp(2.5rem, 6vw, 3.8rem);
      font-weight: 900;
      color: var(--primary-dark);
      line-height: 1.1;
      margin: 8px 0;
    }

    .p2-hero .big-score {
      color: var(--secondary-dark);
    }

    .predicate-badge {
      display: inline-block;
      background: var(--secondary);
      color: #ffffff;
      padding: 6px 16px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 0.95rem;
    }

    .summary-table {
      width: 100%;
      border-collapse: collapse;
      margin: 16px 0 24px;
    }

    .summary-table th, .summary-table td {
      border: 1px solid var(--border);
      padding: 12px;
      text-align: left;
    }

    .summary-table th {
      background: var(--bg-subtle);
      color: var(--primary-dark);
      font-weight: 800;
    }

    /* Desain Piagam Visual */
    .certificate-wrapper {
      border: 8px double var(--primary);
      border-radius: 16px;
      padding: 28px 20px;
      background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
      text-align: center;
      position: relative;
      margin-top: 24px;
      box-shadow: var(--shadow-md);
    }

    .cert-header {
      color: var(--primary-dark);
      font-size: 0.9rem;
      font-weight: 800;
      letter-spacing: 1.5px;
      text-transform: uppercase;
    }

    .cert-title {
      font-size: clamp(1.5rem, 4vw, 2.2rem);
      font-weight: 900;
      color: var(--accent);
      margin: 8px 0 14px;
      letter-spacing: 0.5px;
    }

    .cert-name {
      font-size: clamp(1.3rem, 3.2vw, 1.8rem);
      font-weight: 800;
      color: var(--text-main);
      border-bottom: 2px solid var(--primary);
      display: inline-block;
      padding: 2px 24px 6px;
      margin: 8px 0;
    }

    .cert-pkbm {
      font-weight: 700;
      color: var(--text-muted);
      margin-bottom: 14px;
    }

    .cert-footer {
      display: flex;
      justify-content: space-around;
      align-items: flex-end;
      margin-top: 28px;
      flex-wrap: wrap;
      gap: 20px;
      font-size: 0.9rem;
    }

    /* ==========================================================================
       MODAL DIALOG KONFIRMASI & TOAST NOTIFIKASI (PENGGANTI ALERT/CONFIRM)
       ========================================================================== */
    .toast-box {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(100px);
      background: #0f172a;
      color: #ffffff;
      padding: 14px 22px;
      border-radius: 999px;
      font-weight: 700;
      box-shadow: 0 10px 25px rgba(0,0,0,0.25);
      z-index: 200;
      opacity: 0;
      transition: all 0.25s ease;
      max-width: 90vw;
      text-align: center;
    }

    .toast-box.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.6);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 150;
    }

    .modal-backdrop.show {
      display: flex;
    }

    .modal-card {
      background: #ffffff;
      border-radius: var(--radius-lg);
      max-width: 440px;
      width: 100%;
      padding: 24px;
      box-shadow: var(--shadow-md);
    }

    /* Kanvas Konfeti */
    #confetti-canvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 120;
    }

    /* ==========================================================================
       ATURAN CETAK / SIMPAN PDF KHUSUS PIAGAM
       ========================================================================== */
    @media print {
      body {
        background: #ffffff !important;
      }
      .app-header, .no-print, .btn-row, .score-hero-grid, .summary-table, .print-hide-intro {
        display: none !important;
      }
      .main-container {
        max-width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      .card {
        box-shadow: none !important;
        border: none !important;
        padding: 0 !important;
      }
      .certificate-wrapper {
        margin-top: 0 !important;
        page-break-inside: avoid;
        border: 8px double #0f52ba !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }
    }
  </style>
</head>
<body>

  <!-- Kanvas untuk efek selebrasi konfeti -->
  <canvas id="confetti-canvas"></canvas>

  <!-- Header Aplikasi -->
  <header class="app-header">
    <div class="header-inner">
      <div class="brand-box">
        <span class="brand-badge">Paket A • IPA</span>
        <div class="brand-title">Akademi Penjaga Indera</div>
      </div>
      <div class="header-controls">
        <div class="score-pill" id="header-p1-pill" aria-label="Skor Pemain 1">
          <span id="header-p1-label">Skor:</span>
          <span id="header-score-p1">0</span><span>/100</span>
        </div>
        <div class="score-pill p2" id="header-p2-pill" style="display: none;" aria-label="Skor Pemain 2">
          <span id="header-p2-label">P2:</span>
          <span id="header-score-p2">0</span><span>/100</span>
        </div>
        <button type="button" class="icon-btn" id="btn-mute" aria-label="Suara Efek">
          <span id="mute-icon">🔊</span>
          <span id="mute-label">Suara</span>
        </button>
      </div>
    </div>
  </header>

  <main class="main-container" id="main-container">

    <!-- ======================================================================
         HALAMAN 1: PEMBUKA & PILIH MODE (1 PEMAIN / 2 PEMAIN PID)
         ====================================================================== -->
    <section id="screen-welcome" class="screen active" aria-labelledby="welcome-heading">
      <div class="card">
        <span class="mission-tag">Misi Eksplorasi Sains Tubuh Manusia</span>
        <h1 id="welcome-heading">Selamat Datang di Akademi Penjaga Indera!</h1>
        <p>
          Selidiki <strong>bagaimana bentuk unik setiap pancaindra bekerja sama mendukung fungsinya</strong>. Pilih mode bermain yang sesuai dengan perangkat Anda (HP mandiri atau Papan Interaktif Digital / PID untuk 2 orang bersamaan).
        </p>

        <!-- Ilustrasi SVG Inline 5 Pancaindra -->
        <div class="senses-showcase" aria-label="Ilustrasi Lima Pancaindra">
          <div class="sense-chip">
            <svg viewBox="0 0 64 64" fill="none" aria-hidden="true">
              <path d="M6 32C13 18 22 13 32 13C42 13 51 18 58 32C51 46 42 51 32 51C22 51 13 46 6 32Z" fill="#EFF6FF" stroke="#0F52BA" stroke-width="3.5"/>
              <circle cx="32" cy="32" r="11" fill="#0D9488"/>
              <circle cx="32" cy="32" r="5" fill="#0F172A"/>
              <circle cx="35" cy="28" r="2.2" fill="#FFFFFF"/>
            </svg>
            <span>Indera Penglihat</span>
          </div>
          <div class="sense-chip">
            <svg viewBox="0 0 64 64" fill="none" aria-hidden="true">
              <path d="M22 16C22 10 38 8 44 18C50 28 45 43 38 50C33 55 25 54 24 47C23 42 29 40 31 35C33 30 28 24 23 26" stroke="#D97706" stroke-width="4" stroke-linecap="round"/>
              <path d="M31 20C36 20 39 26 36 33" stroke="#0F52BA" stroke-width="3" stroke-linecap="round"/>
            </svg>
            <span>Indera Pendengar</span>
          </div>
          <div class="sense-chip">
            <svg viewBox="0 0 64 64" fill="none" aria-hidden="true">
              <path d="M32 12L26 36C22 38 19 43 22 47C25 50 30 47 32 47C34 47 39 50 42 47C45 43 42 38 38 36L35 24" stroke="#0F52BA" stroke-width="3.8" stroke-linecap="round" stroke-linejoin="round"/>
              <circle cx="26" cy="43" r="2.2" fill="#0D9488"/>
              <circle cx="38" cy="43" r="2.2" fill="#0D9488"/>
            </svg>
            <span>Indera Pembau</span>
          </div>
          <div class="sense-chip">
            <svg viewBox="0 0 64 64" fill="none" aria-hidden="true">
              <path d="M14 22C24 26 40 26 50 22" stroke="#0F172A" stroke-width="3.5" stroke-linecap="round"/>
              <path d="M20 24V38C20 46 25 52 32 52C39 52 44 46 44 38V24" fill="#FEE2E2" stroke="#B91C1C" stroke-width="3.5"/>
              <line x1="32" y1="26" x2="32" y2="44" stroke="#B91C1C" stroke-width="2.5" stroke-linecap="round"/>
            </svg>
            <span>Indera Pengecap</span>
          </div>
          <div class="sense-chip">
            <svg viewBox="0 0 64 64" fill="none" aria-hidden="true">
              <path d="M10 38C18 34 26 34 32 34C38 34 46 34 54 38V50H10V38Z" fill="#FEF3C7" stroke="#D97706" stroke-width="3.5"/>
              <path d="M22 34V22M32 34V18M42 34V22" stroke="#0D9488" stroke-width="3" stroke-linecap="round"/>
              <circle cx="32" cy="14" r="3" fill="#0F52BA"/>
            </svg>
            <span>Indera Peraba</span>
          </div>
        </div>

        <!-- Pilihan Mode Permainan -->
        <h3>Pilih Mode Permainan:</h3>
        <div class="mode-selector-grid">
          <button type="button" class="mode-card selected" id="mode-btn-1p">
            <div class="mode-card-title">
              <span>👤 1 Pemain (Mandiri)</span>
              <span id="check-1p">✅</span>
            </div>
            <p class="text-muted" style="font-size: 0.92rem; margin-bottom: 0;">
              Cocok untuk belajar mandiri di HP, tablet, atau laptop.
            </p>
          </button>

          <button type="button" class="mode-card" id="mode-btn-2p">
            <div class="mode-card-title">
              <span>👥 2 Pemain Bersamaan (PID)</span>
              <span id="check-2p">⚪</span>
            </div>
            <p class="text-muted" style="font-size: 0.92rem; margin-bottom: 0;">
              Layar terbelah kiri &amp; kanan! Dua warga belajar dapat menjawab bersamaan di Papan Interaktif Digital.
            </p>
          </button>
        </div>

        <!-- Identitas Opsional Warga Belajar -->
        <div class="form-grid cols-2" id="identity-form-grid">
          <div class="form-group">
            <label for="input-name-p1" id="label-name-p1">Nama Panggilan (Opsional)</label>
            <input type="text" id="input-name-p1" class="form-control" placeholder="Contoh: Budi" maxlength="35">
          </div>
          <div class="form-group" id="group-name-p2" style="display: none;">
            <label for="input-name-p2">Nama Pemain 2 / Kanan (Opsional)</label>
            <input type="text" id="input-name-p2" class="form-control" placeholder="Contoh: Siti" maxlength="35">
          </div>
          <div class="form-group">
            <label for="input-pkbm">Asal PKBM / Sanggar (Opsional)</label>
            <input type="text" id="input-pkbm" class="form-control" placeholder="Contoh: PKBM Nurul Hidayah" maxlength="50">
          </div>
        </div>

        <button type="button" id="btn-to-guide" class="btn btn-primary btn-block">
          Mulai Petualangan Belajar →
        </button>
      </div>
    </section>

    <!-- ======================================================================
         HALAMAN 2: TUJUAN PEMBELAJARAN & PETUNJUK BERMAIN
         ====================================================================== -->
    <section id="screen-guide" class="screen" aria-labelledby="guide-heading">
      <div class="card">
        <span class="mission-tag">Panduan Akademi</span>
        <h2 id="guide-heading">Tujuan &amp; Petunjuk Misi</h2>

        <div class="goal-box">
          <h3>🎯 Tujuan Pembelajaran</h3>
          <p style="margin-bottom: 0;">
            Melalui simulasi dan pemecahan kasus pada aplikasi ini, peserta didik mampu <strong>menganalisis hubungan antara bentuk serta fungsi pancaindra</strong> manusia dalam kehidupan sehari-hari.
          </p>
        </div>

        <h3>📋 Aturan Main &amp; Penilaian</h3>
        <ul class="guide-list">
          <li class="guide-item">
            <div class="guide-num">1</div>
            <div>
              <strong>Selesaikan 3 Misi Berbeda (Total 8 Soal):</strong> Terdiri dari Misi Pilihan Ganda Analitis (3 soal), Misi Cocokkan Bagian &amp; Cara Kerja (3 soal), serta Misi Urutkan Proses Indera (2 soal).
            </div>
          </li>
          <li class="guide-item">
            <div class="guide-num">2</div>
            <div>
              <strong>Cara Bermain 2 Orang Bersamaan (Mode PID):</strong> Layar dibagi menjadi <strong>Zona Kiri (Pemain 1)</strong> dan <strong>Zona Kanan (Pemain 2)</strong>. Masing-masing pemain memilih jawabannya sendiri lalu menekan tombol <em>Kunci Jawaban</em> di sisi masing-masing sebelum hasil dibuka bersama.
            </div>
          </li>
          <li class="guide-item">
            <div class="guide-num">3</div>
            <div>
              <strong>Skor Maksimal 100 Poin &amp; Mode Latihan Ulang:</strong> Setiap soal bernilai hingga 100 poin total. Misi yang sudah selesai dapat diulang sebagai <em>Latihan Ulang</em> tanpa mengubah skor resmi.
            </div>
          </li>
          <li class="guide-item">
            <div class="guide-num">4</div>
            <div>
              <strong>Piagam &amp; Laporan Belajar:</strong> Halaman Hasil Akhir dan Piagam Penghargaan akan terbuka setelah ketiga misi selesai dikerjakan.
            </div>
          </li>
        </ul>

        <div class="btn-row">
          <button type="button" id="btn-back-welcome" class="btn btn-outline">
            ← Kembali
          </button>
          <button type="button" id="btn-to-hub" class="btn btn-primary" style="flex: 1;">
            Masuk ke Daftar Misi →
          </button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         HALAMAN 3: MENU MISI (MISSION HUB)
         ====================================================================== -->
    <section id="screen-hub" class="screen" aria-labelledby="hub-heading">
      <div class="card">
        <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 12px; margin-bottom: 12px;">
          <div>
            <span class="mission-tag" id="hub-greeting">Halo, Penjaga Indera!</span>
            <h2 id="hub-heading" style="margin-bottom: 4px;">Peta Misi Pancaindra</h2>
            <p class="text-muted" style="margin-bottom: 0;">Pilih misi di bawah ini. Selesaikan ketiganya untuk membuka Hasil Akhir.</p>
          </div>
          <button type="button" id="btn-hub-guide" class="btn btn-outline" style="min-height: 48px; padding: 8px 16px;">
            ℹ️ Petunjuk
          </button>
        </div>

        <!-- Panel Progres -->
        <div class="progress-panel">
          <div class="progress-top">
            <span>Progres Kelulusan Misi: <strong id="hub-progress-text">0 dari 3 Misi Selesai</strong></span>
            <span id="hub-score-summary">Skor Resmi: 0 / 100</span>
          </div>
          <div class="progress-bar-bg" role="progressbar" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0" id="hub-progress-bar-wrap">
            <div class="progress-bar-fill" id="hub-progress-fill"></div>
          </div>
        </div>

        <!-- Daftar 3 Misi -->
        <div class="mission-grid" id="mission-cards-container"></div>

        <!-- Navigasi Bawah Hub -->
        <div class="btn-row" style="justify-content: space-between; align-items: center; border-top: 2px solid var(--bg-subtle); padding-top: 20px;">
          <button type="button" id="btn-reset-from-hub" class="btn btn-danger-outline">
            ↺ Reset Sesi
          </button>
          <button type="button" id="btn-to-result" class="btn btn-secondary" disabled>
            🔒 Selesaikan Semua Misi untuk Hasil Akhir
          </button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         HALAMAN 4: AREA BERMAIN MISI (MENDUKUNG 1 PEMAIN & 2 PEMAIN PID)
         ====================================================================== -->
    <section id="screen-mission" class="screen" aria-labelledby="mission-title-heading">
      <div class="card">
        <!-- Banner Mode Latihan Ulang -->
        <div id="practice-mode-banner" class="practice-banner" style="display: none;">
          <span>🔄</span>
          <div>
            <strong>Mode Latihan Ulang:</strong> Anda sedang mengulang misi ini. Jawaban benar tidak menambah atau mengubah skor resmi sesi.
          </div>
        </div>

        <div class="question-header">
          <div>
            <span class="mission-tag" id="mission-badge-name">Misi 1</span>
            <h2 id="mission-title-heading" style="margin-bottom: 0;">Judul Misi</h2>
          </div>
          <div class="q-counter" id="question-progress-label">Soal 1 dari 3</div>
        </div>

        <!-- Area Konten Soal Dinamis (1 Kolom atau 2 Kolom Split PID) -->
        <div id="question-render-area"></div>

        <!-- Panel Umpan Balik Instan -->
        <div id="feedback-box" class="feedback-panel" role="alert">
          <div class="feedback-title" id="feedback-title"></div>
          <p id="feedback-explanation" style="margin-bottom: 0;"></p>
        </div>

        <!-- Tombol Kontrol Soal -->
        <div class="btn-row" style="justify-content: space-between;">
          <button type="button" id="btn-quit-mission" class="btn btn-outline">
            ← Menu Misi
          </button>
          <div style="display: flex; gap: 10px; flex-wrap: wrap;">
            <button type="button" id="btn-submit-answer" class="btn btn-primary">
              Periksa Jawaban
            </button>
            <button type="button" id="btn-next-question" class="btn btn-secondary" style="display: none;">
              Lanjut →
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         HALAMAN 5: HASIL AKHIR & PIAGAM PENGHARGAAN
         ====================================================================== -->
    <section id="screen-result" class="screen" aria-labelledby="result-heading">
      <div class="card">
        <div class="print-hide-intro">
          <span class="mission-tag">Evaluasi Akhir Selesai</span>
          <h2 id="result-heading">Laporan Hasil Belajar Pancaindra</h2>
        </div>

        <!-- Ringkasan Skor (1 atau 2 Pemain) -->
        <div class="score-hero-grid" id="score-hero-grid">
          <div class="score-hero">
            <div style="font-weight: 800; color: var(--primary-dark);" id="res-p1-title">Skor Akhir Capaian Analisis</div>
            <div class="big-score"><span id="final-score-p1">0</span><span style="font-size: 1.4rem;">/100</span></div>
            <div class="predicate-badge" id="final-predicate-p1">Penjaga Indera</div>
          </div>

          <div class="score-hero p2-hero" id="res-p2-card" style="display: none;">
            <div style="font-weight: 800; color: var(--secondary-dark);" id="res-p2-title">Pemain 2</div>
            <div class="big-score"><span id="final-score-p2">0</span><span style="font-size: 1.4rem;">/100</span></div>
            <div class="predicate-badge" id="final-predicate-p2" style="background: var(--primary);">Penjaga Indera</div>
          </div>
        </div>

        <!-- Tabel Rincian Per Misi -->
        <table class="summary-table" aria-label="Rincian Skor per Misi">
          <thead id="result-table-head">
            <tr>
              <th>Misi Pembelajaran</th>
              <th>Jumlah Benar</th>
              <th>Poin Diperoleh</th>
            </tr>
          </thead>
          <tbody id="result-breakdown-body"></tbody>
        </table>

        <!-- Piagam Penghargaan Siap Cetak / PDF -->
        <div class="certificate-wrapper" id="certificate-area">
          <div class="cert-header">Program Pendidikan Kesetaraan Paket A • Mata Pelajaran IPA</div>
          <div class="cert-title">PIAGAM PENGHARGAAN</div>
          <p style="margin-bottom: 4px;">Diberikan kepada Warga Belajar:</p>
          <div class="cert-name" id="cert-student-name">Warga Belajar Paket A</div>
          <div class="cert-pkbm" id="cert-student-pkbm">Satuan Pendidikan Nonformal / PKBM</div>
          <p style="max-width: 680px; margin: 0 auto 14px;" id="cert-body-text">
            Telah berhasil menyelesaikan seluruh rangkaian tantangan interaktif pada materi <strong>Bentuk dan Fungsi Pancaindra</strong> dengan predikat <strong id="cert-predicate-inline">Sangat Baik</strong> dan perolehan skor <strong id="cert-score-inline">100/100</strong>.
          </p>
          <div class="cert-footer">
            <div>
              <div style="font-weight: 700;" id="cert-date">Tanggal Selesai</div>
              <div class="text-muted" style="font-size: 0.82rem;">Akademi Penjaga Indera</div>
            </div>
            <div>
              <svg width="64" height="64" viewBox="0 0 64 64" fill="none" aria-hidden="true">
                <circle cx="32" cy="32" r="28" fill="#FEF3C7" stroke="#D97706" stroke-width="3"/>
                <path d="M22 32L29 39L43 25" stroke="#15803D" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
              <div style="font-weight: 800; color: var(--primary-dark); font-size: 0.82rem;">LULUS KOMPETENSI</div>
            </div>
          </div>
        </div>

        <!-- Tombol Aksi Hasil Akhir -->
        <div class="btn-row no-print">
          <button type="button" id="btn-print-cert" class="btn btn-primary">
            🖨️ Cetak / Simpan PDF Piagam
          </button>
          <button type="button" id="btn-copy-report" class="btn btn-secondary">
            📋 Salin Laporan Belajar
          </button>
          <button type="button" id="btn-result-to-hub" class="btn btn-outline">
            ← Kembali ke Menu Misi
          </button>
          <button type="button" id="btn-reset-from-result" class="btn btn-danger-outline">
            ↺ Reset Sesi Baru
          </button>
        </div>
      </div>
    </section>

  </main>

  <!-- Modal Konfirmasi Reset Sesi -->
  <div id="reset-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="modal-reset-title">
    <div class="modal-card">
      <h3 id="modal-reset-title">Reset Sesi Belajar?</h3>
      <p>
        Tindakan ini akan menghapus seluruh skor, progres misi, dan nama peserta pada sesi ini agar bisa dimulai dari awal. Lanjutkan?
      </p>
      <div class="btn-row" style="justify-content: flex-end;">
        <button type="button" id="btn-cancel-reset" class="btn btn-outline">Batal</button>
        <button type="button" id="btn-confirm-reset" class="btn btn-danger-outline" style="background: var(--danger); color: #fff;">Ya, Reset Sesi</button>
      </div>
    </div>
  </div>

  <!-- Toast Notifikasi -->
  <div id="toast-notification" class="toast-box" role="status" aria-live="polite"></div>

  <script>
    (function () {
      "use strict";

      /* ========================================================================
         1. BANK DATA MISI & SOAL (TOTAL 8 SOAL ANALITIS PANCAINDRA)
         ======================================================================== */
      const SVG_ICONS = {
        mata: `<svg viewBox="0 0 64 64" fill="none"><path d="M6 32C13 18 22 13 32 13C42 13 51 18 58 32C51 46 42 51 32 51C22 51 13 46 6 32Z" fill="#EFF6FF" stroke="#0F52BA" stroke-width="3.5"/><circle cx="32" cy="32" r="11" fill="#0D9488"/><circle cx="32" cy="32" r="5" fill="#0F172A"/><circle cx="35" cy="28" r="2.2" fill="#FFFFFF"/></svg>`,
        telinga: `<svg viewBox="0 0 64 64" fill="none"><path d="M22 16C22 10 38 8 44 18C50 28 45 43 38 50C33 55 25 54 24 47C23 42 29 40 31 35C33 30 28 24 23 26" stroke="#D97706" stroke-width="4" stroke-linecap="round"/><path d="M31 20C36 20 39 26 36 33" stroke="#0F52BA" stroke-width="3" stroke-linecap="round"/></svg>`,
        lidah: `<svg viewBox="0 0 64 64" fill="none"><path d="M14 22C24 26 40 26 50 22" stroke="#0F172A" stroke-width="3.5" stroke-linecap="round"/><path d="M20 24V38C20 46 25 52 32 52C39 52 44 46 44 38V24" fill="#FEE2E2" stroke="#B91C1C" stroke-width="3.5"/><line x1="32" y1="26" x2="32" y2="44" stroke="#B91C1C" stroke-width="2.5" stroke-linecap="round"/></svg>`,
        hidung: `<svg viewBox="0 0 64 64" fill="none"><path d="M32 12L26 36C22 38 19 43 22 47C25 50 30 47 32 47C34 47 39 50 42 47C45 43 42 38 38 36L35 24" stroke="#0F52BA" stroke-width="3.8" stroke-linecap="round" stroke-linejoin="round"/><circle cx="26" cy="43" r="2.2" fill="#0D9488"/><circle cx="38" cy="43" r="2.2" fill="#0D9488"/></svg>`,
        kulit: `<svg viewBox="0 0 64 64" fill="none"><path d="M10 38C18 34 26 34 32 34C38 34 46 34 54 38V50H10V38Z" fill="#FEF3C7" stroke="#D97706" stroke-width="3.5"/><path d="M22 34V22M32 34V18M42 34V22" stroke="#0D9488" stroke-width="3" stroke-linecap="round"/><circle cx="32" cy="14" r="3" fill="#0F52BA"/></svg>`
      };

      const MISSIONS = [
        {
          id: 0,
          code: "Misi 1",
          title: "Laboratorium Bentuk & Fungsi",
          typeLabel: "Pilihan Ganda Analitis",
          description: "Analisis mengapa bentuk fisik bagian mata, telinga, dan lidah dirancang khusus sesuai tugasnya.",
          questions: [
            {
              type: "mcq",
              icon: SVG_ICONS.mata,
              context: "Pengamatan Struktur Mata",
              prompt: "Lensa mata memiliki bentuk cembung (melengkung ke luar) dan bersifat elastis (dapat menebal atau menipis). Apa hubungan bentuk lensa mata tersebut dengan fungsinya?",
              options: [
                "Membelokkan dan memfokuskan sinar cahaya agar jatuh tepat di retina saat melihat benda dekat maupun jauh",
                "Menghalangi seluruh cahaya terang agar tidak masuk ke bagian dalam bola mata",
                "Mengubah warna benda yang dilihat menjadi sinyal bunyi menuju otak",
                "Menghasilkan air mata untuk membasahi permukaan luar kelopak mata"
              ],
              correctIndex: 0,
              explanation: "Bentuk cembung dan kelenturan lensa mata (daya akomodasi) memungkinkan cahaya dibiaskan dan difokuskan tepat pada retina, sehingga bayangan benda dekat maupun jauh terlihat tajam."
            },
            {
              type: "mcq",
              icon: SVG_ICONS.telinga,
              context: "Pengamatan Struktur Telinga Luar",
              prompt: "Daun telinga manusia berbentuk lebar, berlekuk-lekuk, dan tersusun dari tulang rawan yang lentur. Mengapa bentuk daun telinga seperti itu sangat membantu fungsi pendengaran?",
              options: [
                "Untuk menyimpan cadangan udara saat manusia berada di tempat tinggi",
                "Untuk menangkap, mengumpulkan, dan memusatkan gelombang bunyi dari lingkungan ke liang telinga",
                "Untuk menghasilkan getaran suara sendiri tanpa memerlukan sumber bunyi dari luar",
                "Untuk menyaring debu halus agar tidak masuk ke saluran pernapasan"
              ],
              correctIndex: 1,
              explanation: "Bentuk daun telinga yang lebar dan berlekuk bekerja seperti corong alami untuk menangkap gelombang bunyi dari berbagai arah dan memusatkannya masuk ke liang telinga."
            },
            {
              type: "mcq",
              icon: SVG_ICONS.lidah,
              context: "Pengamatan Permukaan Lidah",
              prompt: "Jika diamati dengan cermat, permukaan atas lidah tampak kasar karena dipenuhi tonjolan kecil (papila). Apa hubungan struktur permukaan yang kasar tersebut dengan fungsi lidah?",
              options: [
                "Membuat lidah tidak bisa merasakan suhu makanan yang panas atau dingin",
                "Memperluas bidang sentuh dan menampung kuncup pengecap agar zat rasa dalam makanan mudah dideteksi",
                "Mengeraskan makanan yang masuk sehingga gigi tidak perlu mengunyah",
                "Mencegah air liur membasahi rongga mulut saat berbicara"
              ],
              correctIndex: 1,
              explanation: "Tonjolan papila membuat permukaan lidah bertekstur kasar untuk membantu mengaduk makanan sekaligus menjadi tempat kuncup pengecap (reseptor rasa manis, asin, asam, pahit, gurih) menangkap rangsangan kimia."
            }
          ]
        },
        {
          id: 1,
          code: "Misi 2",
          title: "Cocokkan Bagian & Cara Kerja",
          typeLabel: "Menjodohkan Pasangan",
          description: "Pasangkan 3 bagian khusus pancaindra di kolom kiri dengan fungsi mekanis/biologisnya di kolom kanan.",
          questions: [
            {
              type: "match",
              icon: SVG_ICONS.hidung,
              context: "Analisis Struktur Rongga Hidung",
              prompt: "Pasangkan setiap bagian pada indera pembau (hidung) dengan cara kerjanya yang tepat:",
              pairs: [
                {
                  left: "Rambut halus di lubang hidung",
                  right: "Menyaring debu dan kotoran kasar yang terbawa udara"
                },
                {
                  left: "Selaput lendir rongga hidung",
                  right: "Melembapkan udara dan melarutkan zat bau agar terdeteksi"
                },
                {
                  left: "Serabut saraf pembau (olfaktori)",
                  right: "Meneruskan rangsangan bau dari rongga hidung ke otak"
                }
              ],
              explanation: "Rambut hidung menyaring partikel besar, selaput lendir menjaga kelembapan serta melarutkan molekul bau, lalu ujung saraf pembau di bagian atas rongga hidung mengirim sinyal bau ke otak."
            },
            {
              type: "match",
              icon: SVG_ICONS.kulit,
              context: "Analisis Lapisan Kulit Manusia",
              prompt: "Pasangkan struktur pada indera peraba (kulit) dengan fungsi perlindungannya:",
              pairs: [
                {
                  left: "Lapisan epidermis (kulit ari)",
                  right: "Melindungi jaringan di bawahnya dari gesekan dan kuman"
                },
                {
                  left: "Ujung-ujung saraf di lapisan dermis",
                  right: "Mendeteksi sentuhan, tekanan, suhu panas/dingin, dan nyeri"
                },
                {
                  left: "Kelenjar keringat & pori-pori",
                  right: "Mengeluarkan keringat untuk membantu mengatur suhu tubuh"
                }
              ],
              explanation: "Epidermis yang berlapis rapat menjadi perisai terluar tubuh, dermis menyimpan beragam reseptor saraf peraba yang peka, sedangkan kelenjar keringat menjaga suhu tubuh tetap stabil."
            },
            {
              type: "match",
              icon: SVG_ICONS.telinga,
              context: "Analisis Bagian Dalam Telinga",
              prompt: "Pasangkan bagian telinga tengah dan dalam berikut dengan peran fisiknya:",
              pairs: [
                {
                  left: "Gendang telinga (selaput tipis)",
                  right: "Bergetar saat menerima gelombang bunyi dari liang telinga"
                },
                {
                  left: "Tiga tulang pendengaran",
                  right: "Memperkuat dan meneruskan getaran ke telinga bagian dalam"
                },
                {
                  left: "Rumah siput (koklea)",
                  right: "Mengubah getaran cairan menjadi impuls saraf pendengaran"
                }
              ],
              explanation: "Gendang telinga yang tipis mudah bergetar terkena gelombang bunyi, tulang pendengaran memperkuat getaran tersebut, dan sel-sel rambut di dalam rumah siput mengubahnya menjadi sinyal saraf ke otak."
            }
          ]
        },
        {
          id: 2,
          code: "Misi 3",
          title: "Urutkan Alur Kerja Indera",
          typeLabel: "Mengurutkan Tahapan",
          description: "Susun tahapan perjalanan rangsangan cahaya dan bunyi dari organ luar hingga diterjemahkan oleh otak.",
          questions: [
            {
              type: "order",
              icon: SVG_ICONS.mata,
              context: "Alur Proses Melihat Benda",
              prompt: "Urutkan perjalanan cahaya dari luar hingga kita dapat mengenali bentuk benda (dari nomor 1 di atas ke nomor 5 di bawah):",
              correctOrder: [
                "Cahaya pantulan benda masuk menembus kornea yang bening",
                "Cahaya melewati pupil yang mengatur banyak sedikitnya cahaya",
                "Lensa mata memfokuskan cahaya agar membentuk bayangan tajam",
                "Bayangan jatuh tepat pada lapisan retina yang peka cahaya",
                "Saraf optik mengirimkan sinyal penglihatan ke otak untuk diterjemahkan"
              ],
              initialOrder: [
                "Lensa mata memfokuskan cahaya agar membentuk bayangan tajam",
                "Cahaya pantulan benda masuk menembus kornea yang bening",
                "Saraf optik mengirimkan sinyal penglihatan ke otak untuk diterjemahkan",
                "Cahaya melewati pupil yang mengatur banyak sedikitnya cahaya",
                "Bayangan jatuh tepat pada lapisan retina yang peka cahaya"
              ],
              explanation: "Urutan kerja mata yang tepat adalah: Kornea (meneruskan cahaya) → Pupil (mengatur intensitas cahaya) → Lensa (memfokuskan bayangan) → Retina (menangkap bayangan) → Saraf optik ke otak."
            },
            {
              type: "order",
              icon: SVG_ICONS.telinga,
              context: "Alur Proses Mendengar Bunyi",
              prompt: "Urutkan perjalanan gelombang bunyi hingga terdengar sebagai suara yang bermakna (dari nomor 1 di atas ke nomor 5 di bawah):",
              correctOrder: [
                "Daun telinga menangkap gelombang bunyi dan mengarahkannya ke liang telinga",
                "Gelombang bunyi menggetarkan selaput tipis gendang telinga",
                "Getaran diperkuat oleh tiga tulang pendengaran (martil, landasan, sanggurdi)",
                "Getaran masuk ke rumah siput (koklea) dan merangsang sel-sel saraf",
                "Saraf pendengaran menghantarkan sinyal bunyi ke otak"
              ],
              initialOrder: [
                "Getaran diperkuat oleh tiga tulang pendengaran (martil, landasan, sanggurdi)",
                "Daun telinga menangkap gelombang bunyi dan mengarahkannya ke liang telinga",
                "Saraf pendengaran menghantarkan sinyal bunyi ke otak",
                "Gelombang bunyi menggetarkan selaput tipis gendang telinga",
                "Getaran masuk ke rumah siput (koklea) dan merangsang sel-sel saraf"
              ],
              explanation: "Gelombang bunyi ditangkap daun telinga → masuk liang telinga → menggetarkan gendang telinga → diteruskan tulang pendengaran → diubah menjadi sinyal saraf di rumah siput → dikirim ke otak."
            }
          ]
        }
      ];

      /* ========================================================================
         2. STATE SESI GAME (MENDUKUNG 1 PEMAIN & 2 PEMAIN PID)
         ======================================================================== */
      const STORAGE_KEY = "akademi_penjaga_indera_pid_v2";

      const defaultState = () => ({
        playerCount: 1, // 1 atau 2
        studentNameP1: "",
        studentNameP2: "",
        pkbmName: "",
        muted: false,
        missions: [
          { completed: false, correctP1: 0, correctP2: 0 },
          { completed: false, correctP1: 0, correctP2: 0 },
          { completed: false, correctP1: 0, correctP2: 0 }
        ]
      });

      let state = loadState();

      function createEmptyPlayerAttempt(q) {
        return {
          locked: false,
          selectedMcq: null,
          matchSelectedLeft: null,
          matchPairsMap: {},
          currentOrderList: q.type === "order" ? [...q.initialOrder] : []
        };
      }

      let activeSession = {
        missionId: 0,
        questionIndex: 0,
        isPractice: false,
        tempCorrectP1: 0,
        tempCorrectP2: 0,
        answeredCurrent: false,
        p1: null,
        p2: null
      };

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return defaultState();
          const parsed = JSON.parse(raw);
          if (!parsed || !Array.isArray(parsed.missions) || parsed.missions.length !== 3) {
            return defaultState();
          }
          return parsed;
        } catch (e) {
          return defaultState();
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
          // Abaikan jika localStorage diblokir
        }
      }

      /* ========================================================================
         3. PERHITUNGAN SKOR (MAKSIMAL 100 PER PEMAIN, TETAP SAAT LATIHAN ULANG)
         ======================================================================== */
      function calculatePlayerScore(playerKey) {
        const totalQuestions = 8; // 3 + 3 + 2
        const prop = playerKey === "p2" ? "correctP2" : "correctP1";
        const totalCorrect = state.missions.reduce((sum, m) => sum + (m.completed ? (m[prop] || 0) : 0), 0);
        return Math.round((totalCorrect / totalQuestions) * 100);
      }

      function getPredicate(score) {
        if (score >= 88) return "Mahir (Penjaga Indera Utama)";
        if (score >= 75) return "Cakap (Analis Indera Handal)";
        if (score >= 60) return "Berkembang (Penjelajah Indera)";
        return "Perlu Pendampingan (Pemula Indera)";
      }

      function allMissionsCompleted() {
        return state.missions.every((m) => m.completed === true);
      }

      function getPlayerDisplayName(playerNum) {
        if (playerNum === 1) {
          return state.studentNameP1.trim() || (state.playerCount === 2 ? "Pemain 1 (Kiri)" : "Penjaga Indera");
        }
        return state.studentNameP2.trim() || "Pemain 2 (Kanan)";
      }

      /* ========================================================================
         4. AUDIO SINTETIS WEB AUDIO API (TANPA FILE EKSTERNAL)
         ======================================================================== */
      let audioCtx = null;

      function ensureAudioContext() {
        if (!audioCtx) {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (AudioContextClass) {
            audioCtx = new AudioContextClass();
          }
        }
        if (audioCtx && audioCtx.state === "suspended") {
          audioCtx.resume();
        }
      }

      function playTone(freq, duration, type = "sine", delay = 0, gainVal = 0.14) {
        if (state.muted) return;
        try {
          ensureAudioContext();
          if (!audioCtx) return;
          const now = audioCtx.currentTime + delay;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          gain.gain.setValueAtTime(gainVal, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(now);
          osc.stop(now + duration);
        } catch (e) {}
      }

      const SFX = {
        click() {
          playTone(520, 0.07, "triangle", 0, 0.09);
        },
        lock() {
          playTone(620, 0.09, "sine", 0, 0.12);
        },
        correct() {
          playTone(523.25, 0.14, "sine", 0, 0.15);
          playTone(659.25, 0.22, "sine", 0.1, 0.15);
        },
        wrong() {
          playTone(240, 0.18, "sawtooth", 0, 0.1);
          playTone(195, 0.24, "sawtooth", 0.12, 0.1);
        },
        fanfare() {
          playTone(523.25, 0.14, "triangle", 0, 0.15);
          playTone(659.25, 0.14, "triangle", 0.12, 0.15);
          playTone(783.99, 0.16, "triangle", 0.24, 0.15);
          playTone(1046.5, 0.36, "triangle", 0.36, 0.18);
        }
      };

      /* ========================================================================
         5. NAVIGASI ANTAR LAYAR & UI GLOBAL
         ======================================================================== */
      const screens = {
        welcome: document.getElementById("screen-welcome"),
        guide: document.getElementById("screen-guide"),
        hub: document.getElementById("screen-hub"),
        mission: document.getElementById("screen-mission"),
        result: document.getElementById("screen-result")
      };

      function showScreen(name) {
        Object.keys(screens).forEach((key) => {
          screens[key].classList.toggle("active", key === name);
        });
        const mainCont = document.getElementById("main-container");
        if (name === "mission" && state.playerCount === 2) {
          mainCont.classList.add("wide-pid");
        } else {
          mainCont.classList.remove("wide-pid");
        }
        window.scrollTo({ top: 0, behavior: "smooth" });
        updateGlobalHeader();
      }

      function updateGlobalHeader() {
        const s1 = calculatePlayerScore("p1");
        document.getElementById("header-score-p1").textContent = s1;

        const p2Pill = document.getElementById("header-p2-pill");
        if (state.playerCount === 2) {
          document.getElementById("header-p1-label").textContent = `${getPlayerDisplayName(1)}:`;
          document.getElementById("header-p2-label").textContent = `${getPlayerDisplayName(2)}:`;
          document.getElementById("header-score-p2").textContent = calculatePlayerScore("p2");
          p2Pill.style.display = "flex";
        } else {
          document.getElementById("header-p1-label").textContent = "Skor:";
          p2Pill.style.display = "none";
        }

        const muteIcon = document.getElementById("mute-icon");
        const muteLabel = document.getElementById("mute-label");
        muteIcon.textContent = state.muted ? "🔇" : "🔊";
        muteLabel.textContent = state.muted ? "Bisu" : "Suara";
      }

      function showToast(message) {
        const toast = document.getElementById("toast-notification");
        toast.textContent = message;
        toast.classList.add("show");
        clearTimeout(toast._timer);
        toast._timer = setTimeout(() => {
          toast.classList.remove("show");
        }, 3000);
      }

      /* ========================================================================
         6. PENGATURAN MODE 1 PEMAIN VS 2 PEMAIN PADA HALAMAN PEMBUKA
         ======================================================================== */
      function applyPlayerModeUI(count) {
        state.playerCount = count;
        const btn1 = document.getElementById("mode-btn-1p");
        const btn2 = document.getElementById("mode-btn-2p");
        const chk1 = document.getElementById("check-1p");
        const chk2 = document.getElementById("check-2p");
        const grpP2 = document.getElementById("group-name-p2");
        const lblP1 = document.getElementById("label-name-p1");
        const grid = document.getElementById("identity-form-grid");

        if (count === 2) {
          btn1.classList.remove("selected");
          btn2.classList.add("selected");
          chk1.textContent = "⚪";
          chk2.textContent = "✅";
          grpP2.style.display = "block";
          lblP1.textContent = "Nama Pemain 1 / Kiri (Opsional)";
          grid.className = "form-grid cols-3";
        } else {
          btn2.classList.remove("selected");
          btn1.classList.add("selected");
          chk2.textContent = "⚪";
          chk1.textContent = "✅";
          grpP2.style.display = "none";
          lblP1.textContent = "Nama Panggilan (Opsional)";
          grid.className = "form-grid cols-2";
        }
        updateGlobalHeader();
      }

      document.getElementById("mode-btn-1p").addEventListener("click", () => {
        SFX.click();
        applyPlayerModeUI(1);
        saveState();
      });

      document.getElementById("mode-btn-2p").addEventListener("click", () => {
        SFX.click();
        applyPlayerModeUI(2);
        saveState();
      });

      /* ========================================================================
         7. RENDER MENU MISI (HUB)
         ======================================================================== */
      function renderHub() {
        const greeting = state.playerCount === 2
          ? `Halo, ${getPlayerDisplayName(1)} & ${getPlayerDisplayName(2)}! (Mode 2 Pemain PID)`
          : `Halo, ${getPlayerDisplayName(1)}!`;
        document.getElementById("hub-greeting").textContent = greeting;

        const completedCount = state.missions.filter((m) => m.completed).length;
        const s1 = calculatePlayerScore("p1");
        const s2 = calculatePlayerScore("p2");
        const pct = Math.round((completedCount / MISSIONS.length) * 100);

        document.getElementById("hub-progress-text").textContent = `${completedCount} dari 3 Misi Selesai`;
        document.getElementById("hub-score-summary").textContent = state.playerCount === 2
          ? `Skor Resmi: ${getPlayerDisplayName(1)} (${s1}) | ${getPlayerDisplayName(2)} (${s2})`
          : `Skor Resmi: ${s1} / 100`;

        document.getElementById("hub-progress-fill").style.width = `${pct}%`;
        document.getElementById("hub-progress-bar-wrap").setAttribute("aria-valuenow", pct);

        const container = document.getElementById("mission-cards-container");
        container.innerHTML = "";

        MISSIONS.forEach((mission, idx) => {
          const mState = state.missions[idx];
          const card = document.createElement("div");
          card.className = `mission-card ${mState.completed ? "completed" : ""}`;

          let statusBadge = `${mission.code} • ${mission.questions.length} Soal`;
          if (mState.completed) {
            statusBadge = state.playerCount === 2
              ? `✓ Selesai (P1: ${mState.correctP1}/${mission.questions.length} | P2: ${mState.correctP2}/${mission.questions.length})`
              : `✓ Selesai (${mState.correctP1}/${mission.questions.length} Benar)`;
          }

          const btnText = mState.completed
            ? "🔄 Latihan Ulang Misi"
            : (state.playerCount === 2 ? "▶ Mulai Duel Misi" : "▶ Mulai Misi");

          const btnClass = mState.completed ? "btn btn-outline btn-block" : "btn btn-primary btn-block";

          card.innerHTML = `
            <div>
              <span class="mission-tag">${statusBadge}</span>
              <h3>${mission.title}</h3>
              <div class="mission-meta" style="margin-bottom: 8px;">Format: ${mission.typeLabel}</div>
              <p class="text-muted" style="font-size: 0.94rem; margin-bottom: 0;">${mission.description}</p>
            </div>
            <button type="button" class="${btnClass}" data-start-mission="${idx}">
              ${btnText}
            </button>
          `;
          container.appendChild(card);
        });

        container.querySelectorAll("[data-start-mission]").forEach((btn) => {
          btn.addEventListener("click", () => {
            SFX.click();
            const mId = Number(btn.getAttribute("data-start-mission"));
            startMission(mId);
          });
        });

        const btnResult = document.getElementById("btn-to-result");
        if (allMissionsCompleted()) {
          btnResult.disabled = false;
          btnResult.textContent = "🏆 Lihat Hasil Akhir & Piagam →";
        } else {
          btnResult.disabled = true;
          btnResult.textContent = `🔒 Selesaikan ${3 - completedCount} Misi Lagi untuk Hasil Akhir`;
        }
      }

      /* ========================================================================
         8. LOGIKA MENJALANKAN MISI & RENDER SOAL (1 PEMAIN & 2 PEMAIN PID)
         ======================================================================== */
      function startMission(missionId) {
        const alreadyDone = state.missions[missionId].completed;
        const firstQ = MISSIONS[missionId].questions[0];

        activeSession = {
          missionId: missionId,
          questionIndex: 0,
          isPractice: alreadyDone,
          tempCorrectP1: 0,
          tempCorrectP2: 0,
          answeredCurrent: false,
          p1: createEmptyPlayerAttempt(firstQ),
          p2: createEmptyPlayerAttempt(firstQ)
        };

        const mission = MISSIONS[missionId];
        document.getElementById("mission-badge-name").textContent = mission.code;
        document.getElementById("mission-title-heading").textContent = mission.title;
        document.getElementById("practice-mode-banner").style.display = alreadyDone ? "flex" : "none";

        renderQuestion();
        showScreen("mission");
      }

      function renderQuestion() {
        const mission = MISSIONS[activeSession.missionId];
        const q = mission.questions[activeSession.questionIndex];

        activeSession.answeredCurrent = false;
        activeSession.p1 = createEmptyPlayerAttempt(q);
        activeSession.p2 = createEmptyPlayerAttempt(q);

        document.getElementById("question-progress-label").textContent =
          `Soal ${activeSession.questionIndex + 1} dari ${mission.questions.length}`;

        const feedbackBox = document.getElementById("feedback-box");
        feedbackBox.className = "feedback-panel";
        feedbackBox.style.display = "none";

        const btnSubmit = document.getElementById("btn-submit-answer");
        const btnNext = document.getElementById("btn-next-question");
        btnSubmit.style.display = "inline-flex";
        btnSubmit.disabled = false;
        btnSubmit.textContent = state.playerCount === 2 ? "Periksa Jawaban Kedua Pemain" : "Periksa Jawaban";
        btnNext.style.display = "none";

        const renderArea = document.getElementById("question-render-area");
        const commonHeaderHtml = `
          <div class="q-visual-box">
            ${q.icon}
            <div>
              <div style="font-size: 0.85rem; font-weight: 800; color: var(--primary); text-transform: uppercase;">${q.context}</div>
              <div style="font-weight: 600; color: var(--text-muted); font-size: 0.92rem;">Perhatikan hubungan antara bentuk anatomi dan cara kerjanya.</div>
            </div>
          </div>
          <div class="q-prompt">${q.prompt}</div>
        `;

        if (state.playerCount === 1) {
          renderArea.innerHTML = `
            ${commonHeaderHtml}
            <div class="single-player-wrap" id="board-p1"></div>
          `;
          renderPlayerBoard("p1", q);
        } else {
          renderArea.innerHTML = `
            ${commonHeaderHtml}
            <div class="dual-board-grid">
              <div class="player-zone p1-zone" id="zone-p1">
                <div>
                  <div class="player-zone-header">
                    <span class="player-badge p1-badge">◀ ${getPlayerDisplayName(1)}</span>
                    <span class="player-lock-status" id="lock-status-p1">Sedang Memilih...</span>
                  </div>
                  <div id="board-p1"></div>
                </div>
                <div style="margin-top: 14px;">
                  <button type="button" class="btn btn-primary btn-block" id="btn-lock-p1">
                    🔒 Kunci Jawaban ${getPlayerDisplayName(1)}
                  </button>
                </div>
              </div>

              <div class="player-zone p2-zone" id="zone-p2">
                <div>
                  <div class="player-zone-header">
                    <span class="player-badge p2-badge">${getPlayerDisplayName(2)} ▶</span>
                    <span class="player-lock-status" id="lock-status-p2">Sedang Memilih...</span>
                  </div>
                  <div id="board-p2"></div>
                </div>
                <div style="margin-top: 14px;">
                  <button type="button" class="btn btn-secondary btn-block" id="btn-lock-p2">
                    🔒 Kunci Jawaban ${getPlayerDisplayName(2)}
                  </button>
                </div>
              </div>
            </div>
          `;
          renderPlayerBoard("p1", q);
          renderPlayerBoard("p2", q);
          bindPlayerLockButtons(q);
        }
      }

      /* Render Interaksi Khusus per Pemain (p1 atau p2) */
      function renderPlayerBoard(pKey, q) {
        const container = document.getElementById(`board-${pKey}`);
        const pState = activeSession[pKey];

        if (q.type === "mcq") {
          const letters = ["A", "B", "C", "D"];
          container.innerHTML = `
            <div class="options-list">
              ${q.options.map((opt, i) => `
                <button type="button" class="option-btn ${pState.selectedMcq === i ? "selected" : ""}" data-player="${pKey}" data-mcq-idx="${i}">
                  <span class="option-letter">${letters[i]}</span>
                  <span>${opt}</span>
                </button>
              `).join("")}
            </div>
          `;

          container.querySelectorAll("[data-mcq-idx]").forEach((btn) => {
            btn.addEventListener("click", () => {
              if (activeSession.answeredCurrent || pState.locked) return;
              SFX.click();
              pState.selectedMcq = Number(btn.getAttribute("data-mcq-idx"));
              container.querySelectorAll("[data-mcq-idx]").forEach((b) => b.classList.remove("selected"));
              btn.classList.add("selected");
            });
          });
        } else if (q.type === "match") {
          const rightIndices = [1, 2, 0];
          container.innerHTML = `
            <p class="text-muted" style="font-size: 0.86rem; margin-bottom: 10px;">
              Ketuk struktur di kiri, lalu ketuk pasangannya di kanan.
            </p>
            <div class="matching-grid">
              <div class="match-col">
                <div class="match-col-title">1. Bagian Indera</div>
                ${q.pairs.map((p, idx) => `
                  <button type="button" class="match-item" data-player="${pKey}" data-left-idx="${idx}">
                    <span>${idx + 1}. ${p.left}</span>
                    <span class="pair-badge" id="${pKey}-left-badge-${idx}" style="display:none;"></span>
                  </button>
                `).join("")}
              </div>
              <div class="match-col">
                <div class="match-col-title">2. Cara Kerja / Fungsi</div>
                ${rightIndices.map((origIdx) => `
                  <button type="button" class="match-item" data-player="${pKey}" data-right-orig="${origIdx}">
                    <span>${q.pairs[origIdx].right}</span>
                    <span class="pair-badge" id="${pKey}-right-badge-${origIdx}" style="display:none;"></span>
                  </button>
                `).join("")}
              </div>
            </div>
          `;
          bindPlayerMatchingEvents(pKey);
        } else if (q.type === "order") {
          container.innerHTML = `
            <p class="text-muted" style="font-size: 0.86rem; margin-bottom: 10px;">
              Gunakan <strong>▲ / ▼</strong> untuk menyusun urutan 1 sampai 5.
            </p>
            <div class="order-list" id="${pKey}-order-list"></div>
          `;
          renderPlayerOrderRows(pKey);
        }
      }

      /* Helper Misi 2 per Pemain */
      function bindPlayerMatchingEvents(pKey) {
        const container = document.getElementById(`board-${pKey}`);
        const pState = activeSession[pKey];

        container.querySelectorAll("[data-left-idx]").forEach((btn) => {
          btn.addEventListener("click", () => {
            if (activeSession.answeredCurrent || pState.locked) return;
            SFX.click();
            pState.matchSelectedLeft = Number(btn.getAttribute("data-left-idx"));
            updatePlayerMatchingVisuals(pKey);
          });
        });

        container.querySelectorAll("[data-right-orig]").forEach((btn) => {
          btn.addEventListener("click", () => {
            if (activeSession.answeredCurrent || pState.locked) return;
            const rOrig = Number(btn.getAttribute("data-right-orig"));
            if (pState.matchSelectedLeft === null) {
              showToast(`${pKey === "p1" ? getPlayerDisplayName(1) : getPlayerDisplayName(2)}: Pilih dulu item di kolom kiri.`);
              return;
            }
            SFX.click();
            const lIdx = pState.matchSelectedLeft;
            Object.keys(pState.matchPairsMap).forEach((k) => {
              if (pState.matchPairsMap[k] === rOrig) {
                delete pState.matchPairsMap[k];
              }
            });
            pState.matchPairsMap[lIdx] = rOrig;
            pState.matchSelectedLeft = null;
            updatePlayerMatchingVisuals(pKey);
          });
        });
      }

      function updatePlayerMatchingVisuals(pKey) {
        const container = document.getElementById(`board-${pKey}`);
        const pState = activeSession[pKey];

        container.querySelectorAll("[data-left-idx]").forEach((btn) => {
          const lIdx = Number(btn.getAttribute("data-left-idx"));
          const badge = document.getElementById(`${pKey}-left-badge-${lIdx}`);
          btn.classList.remove("active-select", "paired");
          if (pState.matchSelectedLeft === lIdx) {
            btn.classList.add("active-select");
          }
          if (pState.matchPairsMap[lIdx] !== undefined) {
            btn.classList.add("paired");
            badge.style.display = "inline-block";
            badge.textContent = `#${lIdx + 1}`;
          } else {
            badge.style.display = "none";
          }
        });

        container.querySelectorAll("[data-right-orig]").forEach((btn) => {
          const rOrig = Number(btn.getAttribute("data-right-orig"));
          const badge = document.getElementById(`${pKey}-right-badge-${rOrig}`);
          btn.classList.remove("paired");
          let matchedLeft = null;
          Object.keys(pState.matchPairsMap).forEach((k) => {
            if (pState.matchPairsMap[k] === rOrig) {
              matchedLeft = Number(k);
            }
          });
          if (matchedLeft !== null) {
            btn.classList.add("paired");
            badge.style.display = "inline-block";
            badge.textContent = `#${matchedLeft + 1}`;
          } else {
            badge.style.display = "none";
          }
        });
      }

      /* Helper Misi 3 per Pemain */
      function renderPlayerOrderRows(pKey, evaluateMode = false, correctOrder = []) {
        const container = document.getElementById(`${pKey}-order-list`);
        if (!container) return;
        const pState = activeSession[pKey];
        const list = pState.currentOrderList;
        const disabledControls = evaluateMode || pState.locked;

        container.innerHTML = list.map((text, idx) => {
          let rowClass = "order-row";
          if (evaluateMode) {
            rowClass += (text === correctOrder[idx]) ? " order-correct" : " order-wrong";
          }
          return `
            <div class="${rowClass}">
              <div class="order-num">${idx + 1}</div>
              <div class="order-text">${text}</div>
              ${!disabledControls ? `
                <div class="order-controls">
                  <button type="button" class="move-btn" data-move-up="${idx}" aria-label="Geser ke atas" ${idx === 0 ? "disabled" : ""}>▲</button>
                  <button type="button" class="move-btn" data-move-down="${idx}" aria-label="Geser ke bawah" ${idx === list.length - 1 ? "disabled" : ""}>▼</button>
                </div>
              ` : ""}
            </div>
          `;
        }).join("");

        if (!disabledControls) {
          container.querySelectorAll("[data-move-up]").forEach((btn) => {
            btn.addEventListener("click", () => {
              const i = Number(btn.getAttribute("data-move-up"));
              if (i > 0) {
                SFX.click();
                const temp = list[i - 1];
                list[i - 1] = list[i];
                list[i] = temp;
                renderPlayerOrderRows(pKey);
              }
            });
          });
          container.querySelectorAll("[data-move-down]").forEach((btn) => {
            btn.addEventListener("click", () => {
              const i = Number(btn.getAttribute("data-move-down"));
              if (i < list.length - 1) {
                SFX.click();
                const temp = list[i + 1];
                list[i + 1] = list[i];
                list[i] = temp;
                renderPlayerOrderRows(pKey);
              }
            });
          });
        }
      }

      /* Tombol Kunci Jawaban Mandiri di Mode 2 Pemain PID */
      function isPlayerSelectionComplete(pKey, q) {
        const pState = activeSession[pKey];
        if (q.type === "mcq") return pState.selectedMcq !== null;
        if (q.type === "match") return Object.keys(pState.matchPairsMap).length >= q.pairs.length;
        if (q.type === "order") return true;
        return false;
      }

      function bindPlayerLockButtons(q) {
        ["p1", "p2"].forEach((pKey, idx) => {
          const btnLock = document.getElementById(`btn-lock-${pKey}`);
          const statusEl = document.getElementById(`lock-status-${pKey}`);
          const pName = getPlayerDisplayName(idx + 1);

          btnLock.addEventListener("click", () => {
            if (activeSession.answeredCurrent) return;
            const pState = activeSession[pKey];

            if (!pState.locked) {
              if (!isPlayerSelectionComplete(pKey, q)) {
                showToast(`${pName}: Lengkapi pilihan jawabanmu dulu sebelum mengunci!`);
                return;
              }
              SFX.lock();
              pState.locked = true;
              statusEl.textContent = "🔒 Jawaban Terkunci";
              statusEl.classList.add("locked");
              btnLock.textContent = "✏️ Ubah Pilihan";
              if (q.type === "order") renderPlayerOrderRows(pKey);
            } else {
              SFX.click();
              pState.locked = false;
              statusEl.textContent = "Sedang Memilih...";
              statusEl.classList.remove("locked");
              btnLock.textContent = `🔒 Kunci Jawaban ${pName}`;
              if (q.type === "order") renderPlayerOrderRows(pKey);
            }

            // Jika kedua pemain sudah mengunci, otomatis periksa jawaban bersama!
            if (activeSession.p1.locked && activeSession.p2.locked) {
              evaluateCurrentQuestion();
            }
          });
        });
      }

      /* ========================================================================
         9. EVALUASI JAWABAN & UMPAN BALIK (1 PEMAIN & 2 PEMAIN PID)
         ======================================================================== */
      function evaluateSinglePlayerBoard(pKey, q) {
        const container = document.getElementById(`board-${pKey}`);
        const pState = activeSession[pKey];
        let isCorrect = false;

        if (q.type === "mcq") {
          isCorrect = (pState.selectedMcq === q.correctIndex);
          container.querySelectorAll("[data-mcq-idx]").forEach((btn) => {
            const idx = Number(btn.getAttribute("data-mcq-idx"));
            btn.disabled = true;
            if (idx === q.correctIndex) {
              btn.classList.add("correct");
            } else if (idx === pState.selectedMcq && !isCorrect) {
              btn.classList.add("wrong");
            }
          });
        } else if (q.type === "match") {
          let allMatch = true;
          for (let i = 0; i < q.pairs.length; i++) {
            const chosenRight = pState.matchPairsMap[i];
            const leftBtn = container.querySelector(`[data-left-idx="${i}"]`);
            const rightBtn = container.querySelector(`[data-right-orig="${chosenRight}"]`);
            leftBtn.disabled = true;
            if (chosenRight === i) {
              leftBtn.classList.add("pair-correct");
              if (rightBtn) rightBtn.classList.add("pair-correct");
            } else {
              allMatch = false;
              leftBtn.classList.add("pair-wrong");
              if (rightBtn) rightBtn.classList.add("pair-wrong");
            }
          }
          container.querySelectorAll("[data-right-orig]").forEach((b) => (b.disabled = true));
          isCorrect = allMatch;
        } else if (q.type === "order") {
          const list = pState.currentOrderList;
          isCorrect = list.every((item, idx) => item === q.correctOrder[idx]);
          renderPlayerOrderRows(pKey, true, q.correctOrder);
        }

        return isCorrect;
      }

      function evaluateCurrentQuestion() {
        if (activeSession.answeredCurrent) return;

        const mission = MISSIONS[activeSession.missionId];
        const q = mission.questions[activeSession.questionIndex];

        if (!isPlayerSelectionComplete("p1", q)) {
          showToast(`${getPlayerDisplayName(1)}: Lengkapi jawaban terlebih dahulu.`);
          return;
        }
        if (state.playerCount === 2 && !isPlayerSelectionComplete("p2", q)) {
          showToast(`${getPlayerDisplayName(2)}: Lengkapi jawaban terlebih dahulu.`);
          return;
        }

        const p1Correct = evaluateSinglePlayerBoard("p1", q);
        let p2Correct = false;

        if (state.playerCount === 2) {
          p2Correct = evaluateSinglePlayerBoard("p2", q);
          document.getElementById("btn-lock-p1").disabled = true;
          document.getElementById("btn-lock-p2").disabled = true;
          document.getElementById("lock-status-p1").textContent = p1Correct ? "✅ Benar" : "❌ Kurang Tepat";
          document.getElementById("lock-status-p2").textContent = p2Correct ? "✅ Benar" : "❌ Kurang Tepat";
        }

        activeSession.answeredCurrent = true;
        if (p1Correct) activeSession.tempCorrectP1 += 1;
        if (state.playerCount === 2 && p2Correct) activeSession.tempCorrectP2 += 1;

        const feedbackBox = document.getElementById("feedback-box");
        const feedbackTitle = document.getElementById("feedback-title");
        const feedbackExp = document.getElementById("feedback-explanation");

        if (state.playerCount === 1) {
          if (p1Correct) SFX.correct(); else SFX.wrong();
          feedbackBox.className = `feedback-panel show ${p1Correct ? "is-correct" : "is-wrong"}`;
          feedbackTitle.textContent = p1Correct
            ? "✅ Analisis Tepat!"
            : "❌ Kurang Tepat — Mari Pelajari Penjelasannya:";
        } else {
          if (p1Correct || p2Correct) SFX.correct(); else SFX.wrong();
          const n1 = getPlayerDisplayName(1);
          const n2 = getPlayerDisplayName(2);
          feedbackBox.className = `feedback-panel show ${(p1Correct && p2Correct) ? "is-correct" : (!p1Correct && !p2Correct ? "is-wrong" : "is-mixed")}`;
          feedbackTitle.textContent = `Hasil Bersama: ${n1} (${p1Correct ? "✅ Benar" : "❌ Salah"}) • ${n2} (${p2Correct ? "✅ Benar" : "❌ Salah"})`;
        }

        feedbackBox.style.display = "block";
        feedbackExp.textContent = q.explanation;

        document.getElementById("btn-submit-answer").style.display = "none";
        const btnNext = document.getElementById("btn-next-question");
        btnNext.style.display = "inline-flex";
        btnNext.textContent = (activeSession.questionIndex < mission.questions.length - 1)
          ? "Soal Berikutnya →"
          : "Selesaikan Misi ✓";
      }

      document.getElementById("btn-submit-answer").addEventListener("click", evaluateCurrentQuestion);

      document.getElementById("btn-next-question").addEventListener("click", () => {
        SFX.click();
        const mission = MISSIONS[activeSession.missionId];
        if (activeSession.questionIndex < mission.questions.length - 1) {
          activeSession.questionIndex += 1;
          renderQuestion();
        } else {
          finishMission();
        }
      });

      function finishMission() {
        const mId = activeSession.missionId;
        if (!activeSession.isPractice) {
          state.missions[mId] = {
            completed: true,
            correctP1: activeSession.tempCorrectP1,
            correctP2: activeSession.tempCorrectP2
          };
          saveState();
          showToast("Misi selesai! Skor resmi diperbarui.");
        } else {
          showToast("Latihan ulang selesai! Skor resmi tetap terjaga.");
        }

        renderHub();
        showScreen("hub");
      }

      /* ========================================================================
         10. HALAMAN HASIL AKHIR, KONFETI, PIAGAM & SALIN LAPORAN
         ======================================================================== */
      function renderResultScreen() {
        const s1 = calculatePlayerScore("p1");
        const pred1 = getPredicate(s1);
        const name1 = getPlayerDisplayName(1);
        const pkbmName = state.pkbmName.trim() || "Program Pendidikan Kesetaraan Paket A";

        const heroGrid = document.getElementById("score-hero-grid");
        const p2Card = document.getElementById("res-p2-card");
        const thead = document.getElementById("result-table-head");
        const tbody = document.getElementById("result-breakdown-body");

        document.getElementById("final-score-p1").textContent = s1;
        document.getElementById("final-predicate-p1").textContent = pred1;

        if (state.playerCount === 2) {
          const s2 = calculatePlayerScore("p2");
          const pred2 = getPredicate(s2);
          const name2 = getPlayerDisplayName(2);

          heroGrid.classList.add("dual");
          p2Card.style.display = "block";
          document.getElementById("res-p1-title").textContent = `Capaian ${name1}`;
          document.getElementById("res-p2-title").textContent = `Capaian ${name2}`;
          document.getElementById("final-score-p2").textContent = s2;
          document.getElementById("final-predicate-p2").textContent = pred2;

          thead.innerHTML = `
            <tr>
              <th>Misi Pembelajaran</th>
              <th>${name1}</th>
              <th>${name2}</th>
            </tr>
          `;
          tbody.innerHTML = MISSIONS.map((m, idx) => {
            const c1 = state.missions[idx].correctP1;
            const c2 = state.missions[idx].correctP2;
            const tot = m.questions.length;
            return `
              <tr>
                <td><strong>${m.code}:</strong> ${m.title}</td>
                <td>${c1}/${tot} benar (${Math.round((c1 / 8) * 100)} poin)</td>
                <td>${c2}/${tot} benar (${Math.round((c2 / 8) * 100)} poin)</td>
              </tr>
            `;
          }).join("");

          document.getElementById("cert-student-name").textContent = `${name1} & ${name2}`;
          document.getElementById("cert-body-text").innerHTML = `
            Telah berhasil menyelesaikan seluruh rangkaian tantangan interaktif pada materi <strong>Bentuk dan Fungsi Pancaindra</strong> (Mode Kolaborasi PID) dengan perolehan skor <strong>${name1}: ${s1}/100</strong> dan <strong>${name2}: ${s2}/100</strong>.
          `;
        } else {
          heroGrid.classList.remove("dual");
          p2Card.style.display = "none";
          document.getElementById("res-p1-title").textContent = "Skor Akhir Capaian Analisis";

          thead.innerHTML = `
            <tr>
              <th>Misi Pembelajaran</th>
              <th>Jumlah Benar</th>
              <th>Poin Diperoleh</th>
            </tr>
          `;
          tbody.innerHTML = MISSIONS.map((m, idx) => {
            const correct = state.missions[idx].correctP1;
            const total = m.questions.length;
            const pts = Math.round((correct / 8) * 100);
            return `
              <tr>
                <td><strong>${m.code}:</strong> ${m.title}</td>
                <td>${correct} dari ${total} soal</td>
                <td><strong>${pts} poin</strong></td>
              </tr>
            `;
          }).join("");

          document.getElementById("cert-student-name").textContent = name1;
          document.getElementById("cert-body-text").innerHTML = `
            Telah berhasil menyelesaikan seluruh rangkaian tantangan interaktif pada materi <strong>Bentuk dan Fungsi Pancaindra</strong> dengan predikat <strong>${pred1}</strong> dan perolehan skor <strong>${s1}/100</strong>.
          `;
        }

        document.getElementById("cert-student-pkbm").textContent = pkbmName;
        const now = new Date();
        document.getElementById("cert-date").textContent = now.toLocaleDateString("id-ID", {
          day: "numeric",
          month: "long",
          year: "numeric"
        });

        SFX.fanfare();
        launchConfetti();
      }

      /* Konfeti Singkat Berbasis Kanvas */
      function launchConfetti() {
        const canvas = document.getElementById("confetti-canvas");
        const ctx = canvas.getContext("2d");
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        const colors = ["#0f52ba", "#0d9488", "#d97706", "#15803d", "#ef4444", "#eab308"];
        const pieces = Array.from({ length: 85 }, () => ({
          x: Math.random() * canvas.width,
          y: Math.random() * -canvas.height,
          w: 8 + Math.random() * 6,
          h: 10 + Math.random() * 8,
          color: colors[Math.floor(Math.random() * colors.length)],
          vy: 2.5 + Math.random() * 3.5,
          vx: -1.5 + Math.random() * 3,
          rot: Math.random() * 360,
          vRot: -4 + Math.random() * 8
        }));

        let frames = 0;
        function animate() {
          frames++;
          ctx.clearRect(0, 0, canvas.width, canvas.height);
          pieces.forEach((p) => {
            p.x += p.vx;
            p.y += p.vy;
            p.rot += p.vRot;
            ctx.save();
            ctx.translate(p.x, p.y);
            ctx.rotate((p.rot * Math.PI) / 180);
            ctx.fillStyle = p.color;
            ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
            ctx.restore();
          });

          if (frames < 150) {
            requestAnimationFrame(animate);
          } else {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
          }
        }
        requestAnimationFrame(animate);
      }

      /* Salin Laporan ke Clipboard */
      function copyReportToClipboard() {
        const s1 = calculatePlayerScore("p1");
        const pred1 = getPredicate(s1);
        const name1 = getPlayerDisplayName(1);
        const pkbmName = state.pkbmName.trim() || "-";

        let lines = [
          "=== LAPORAN BELAJAR AKADEMI PENJAGA INDERA ===",
          "Program: Paket A | Mapel: IPA",
          "Materi: Bentuk dan Fungsi Pancaindra",
          `Asal PKBM: ${pkbmName}`,
          "----------------------------------------------"
        ];

        if (state.playerCount === 2) {
          const s2 = calculatePlayerScore("p2");
          const pred2 = getPredicate(s2);
          const name2 = getPlayerDisplayName(2);
          lines.push(
            `Mode: 2 Pemain Bersamaan (PID)`,
            `Pemain 1 (${name1}): Skor ${s1}/100 (${pred1})`,
            `Pemain 2 (${name2}): Skor ${s2}/100 (${pred2})`,
            "----------------------------------------------",
            `Misi 1: P1 (${state.missions[0].correctP1}/3) | P2 (${state.missions[0].correctP2}/3)`,
            `Misi 2: P1 (${state.missions[1].correctP1}/3) | P2 (${state.missions[1].correctP2}/3)`,
            `Misi 3: P1 (${state.missions[2].correctP1}/2) | P2 (${state.missions[2].correctP2}/2)`
          );
        } else {
          lines.push(
            `Nama Peserta: ${name1}`,
            `Skor Akhir: ${s1}/100`,
            `Predikat: ${pred1}`,
            "----------------------------------------------",
            `Misi 1 (Bentuk & Fungsi): ${state.missions[0].correctP1}/3 benar`,
            `Misi 2 (Cocokkan Cara Kerja): ${state.missions[1].correctP1}/3 benar`,
            `Misi 3 (Urutkan Alur Indera): ${state.missions[2].correctP1}/2 benar`
          );
        }
        lines.push("==============================================");

        const tempArea = document.createElement("textarea");
        tempArea.value = lines.join("\n");
        tempArea.style.position = "fixed";
        tempArea.style.left = "-9999px";
        document.body.appendChild(tempArea);
        tempArea.select();
        try {
          document.execCommand("copy");
          showToast("Laporan belajar berhasil disalin ke papan klip!");
        } catch (e) {
          showToast("Gagal menyalin otomatis. Silakan cetak piagam.");
        }
        document.body.removeChild(tempArea);
      }

      /* ========================================================================
         11. EVENT LISTENER TOMBOL NAVIGASI, MUTE & RESET SESI
         ======================================================================== */
      document.getElementById("btn-mute").addEventListener("click", () => {
        state.muted = !state.muted;
        saveState();
        updateGlobalHeader();
        if (!state.muted) SFX.click();
      });

      document.getElementById("btn-to-guide").addEventListener("click", () => {
        SFX.click();
        state.studentNameP1 = document.getElementById("input-name-p1").value.trim();
        state.studentNameP2 = document.getElementById("input-name-p2").value.trim();
        state.pkbmName = document.getElementById("input-pkbm").value.trim();
        saveState();
        showScreen("guide");
      });

      document.getElementById("btn-back-welcome").addEventListener("click", () => {
        SFX.click();
        showScreen("welcome");
      });

      document.getElementById("btn-to-hub").addEventListener("click", () => {
        SFX.click();
        renderHub();
        showScreen("hub");
      });

      document.getElementById("btn-hub-guide").addEventListener("click", () => {
        SFX.click();
        showScreen("guide");
      });

      document.getElementById("btn-quit-mission").addEventListener("click", () => {
        SFX.click();
        renderHub();
        showScreen("hub");
      });

      document.getElementById("btn-to-result").addEventListener("click", () => {
        if (!allMissionsCompleted()) return;
        SFX.click();
        renderResultScreen();
        showScreen("result");
      });

      document.getElementById("btn-result-to-hub").addEventListener("click", () => {
        SFX.click();
        renderHub();
        showScreen("hub");
      });

      document.getElementById("btn-print-cert").addEventListener("click", () => {
        SFX.click();
        window.print();
      });

      document.getElementById("btn-copy-report").addEventListener("click", () => {
        SFX.click();
        copyReportToClipboard();
      });

      // Modal Reset Sesi
      const resetModal = document.getElementById("reset-modal");
      function openResetModal() {
        SFX.click();
        resetModal.classList.add("show");
      }
      function closeResetModal() {
        SFX.click();
        resetModal.classList.remove("show");
      }

      document.getElementById("btn-reset-from-hub").addEventListener("click", openResetModal);
      document.getElementById("btn-reset-from-result").addEventListener("click", openResetModal);
      document.getElementById("btn-cancel-reset").addEventListener("click", closeResetModal);

      document.getElementById("btn-confirm-reset").addEventListener("click", () => {
        const keepMute = state.muted;
        const keepMode = state.playerCount;
        state = defaultState();
        state.muted = keepMute;
        state.playerCount = keepMode;
        saveState();

        document.getElementById("input-name-p1").value = "";
        document.getElementById("input-name-p2").value = "";
        document.getElementById("input-pkbm").value = "";
        applyPlayerModeUI(keepMode);
        closeResetModal();
        showToast("Sesi belajar berhasil direset ke awal.");
        showScreen("welcome");
      });

      /* ========================================================================
         12. INISIALISASI AWAL SAAT HALAMAN DIMUAT
         ======================================================================== */
      function initApp() {
        document.getElementById("input-name-p1").value = state.studentNameP1 || "";
        document.getElementById("input-name-p2").value = state.studentNameP2 || "";
        document.getElementById("input-pkbm").value = state.pkbmName || "";
        applyPlayerModeUI(state.playerCount || 1);
        updateGlobalHeader();
      }

      initApp();
    })();
  </script>
</body>
</html>
