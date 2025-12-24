<template>
  <nav class="navbar">
    <div class="nav-inner">
      <div class="logo-area">
        <span class="logo-icon">🌐</span>
        <span class="site-name">WST</span>
      </div>

      <ul class="nav-links">
        <li><NuxtLink to="/">หน้าหลัก</NuxtLink></li>
        <li><NuxtLink to="/base/by">เกี่ยวกับโรงเรียน</NuxtLink></li>
        <li><NuxtLink to="/base/about">บุคลากร</NuxtLink></li>
        <li><NuxtLink to="https://selfservice.ksp.or.th/ksp-esv/index.jbx">สำหรับครู</NuxtLink></li>
        <li><NuxtLink to="https://wst.epp5all.net/epp5th_login.php">สำหรับนักเรียน</NuxtLink></li>
      </ul>
    </div>
  </nav>
</template>

<style scoped>
/* ...existing code... */
.navbar {
  background-color: rgb(117, 12, 138);
  padding: 1rem 2rem;
  border-bottom: 1px solid #490549;
}

/* container centers the nav-links; logo is absolutely positioned to the left */
.nav-inner {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center; /* centers the ul.nav-links */
  width: 100%;
}

/* logo stays at left edge */
.logo-area {
  position: absolute;
  left: 1.5rem; /* adjust spacing from left edge */
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.logo-icon { font-size: 1.25rem; }
.site-name { color: #fff; font-weight: 700; }

/* the nav links in the center */
.nav-links {
  display: flex;
  gap: 2rem;
  list-style: none;
  margin: 0;
  padding: 0;
  align-items: center;
}

/* NuxtLink renders an <a>, this keeps link styles */
a {
  color: white;
  text-decoration: none;
  font-weight: 600;
}
/* ...existing code... */
</style>