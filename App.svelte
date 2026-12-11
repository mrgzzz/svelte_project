<script>
  import Table from './Table.svelte';
  import Filters from './dashboard/Filters.svelte';
  import Info from './dashboard/Info.svelte';
</script>

<div class="main">
  <button>☰</button>
  
  <nav id="Sidenav">
    <div class="logo-class">
      <img src="/logo.png" alt="logo">
      <h3>Car archive</h3>
    </div>
    <div class="search-input">
      <input type="text" placeholder="Поиск...">
    </div>
    <div class="nav-menu">
      <ul>
        <li><a href="#" class="active">Дашборд</a></li>
        <li><a href="#">Рейсы</a></li>
        <li><a href="#">Ремонты</a></li>
        <li><a href="#">Журнал операций</a></li>
      </ul>
    </div>
    <div class="nav-footer">
      <p>2026 СПК</p>
    </div>
  </nav>

  <div id="Dashboard" class="dashboard">
    <section id="dashboard" class="page active">
      <h1>Дашборд</h1>
      <p>Сводка по транспортным средствам</p>

      <Info />

      <Filters />    

      <Table />

    </section>
  </div>
</div>