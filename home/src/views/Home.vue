<template>
  <div class="home-container">
    <div class="welcome-card">
      <img src="@/assets/logo.png" alt="Logo" class="logo">
      <h1>微前端基座应用</h1>
      <p class="subtitle">基于 single-spa 的微前端架构演示</p>
      
      <div class="app-links">
        <router-link to="/app1" class="app-link">
          <div class="app-icon">📱</div>
          <div class="app-info">
            <h3>子应用 1</h3>
            <p>访问第一个子应用</p>
          </div>
        </router-link>
        
        <router-link to="/app2" class="app-link">
          <div class="app-icon">🎯</div>
          <div class="app-info">
            <h3>子应用 2</h3>
            <p>访问第二个子应用</p>
          </div>
        </router-link>
      </div>
      
      <div class="info-panel">
        <h4>当前环境信息</h4>
        <ul>
          <li>基座应用端口：8083</li>
          <li>子应用1端口：8081（/app1）</li>
          <li>子应用2端口：8082（/app2）</li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomeView',
  data() {
    return {
      // 组件数据
    }
  }
}
</script>

<style scoped>
.home-container {
  min-height: calc(100vh - 120px);
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.welcome-card {
  background: white;
  border-radius: 20px;
  padding: 40px;
  max-width: 600px;
  width: 100%;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.logo {
  width: 100px;
  height: 100px;
  margin-bottom: 20px;
}

h1 {
  color: #2c3e50;
  margin-bottom: 10px;
  font-size: 2.5em;
}

.subtitle {
  color: #7f8c8d;
  font-size: 1.2em;
  margin-bottom: 40px;
}

.app-links {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-bottom: 40px;
}

.app-link {
  display: flex;
  align-items: center;
  padding: 20px;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  text-decoration: none;
  color: #333;
  transition: all 0.3s ease;
  flex: 1;
  background: #f8f9fa;
}

.app-link:hover {
  border-color: #42b983;
  background: #e8f5e9;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.app-icon {
  font-size: 2em;
  margin-right: 15px;
}

.app-info h3 {
  margin: 0 0 5px 0;
  color: #2c3e50;
}

.app-info p {
  margin: 0;
  color: #7f8c8d;
  font-size: 0.9em;
}

.info-panel {
  background: #f5f5f5;
  border-radius: 8px;
  padding: 20px;
  text-align: left;
}

.info-panel h4 {
  margin: 0 0 10px 0;
  color: #2c3e50;
}

.info-panel ul {
  margin: 0;
  padding-left: 20px;
  color: #666;
}

.info-panel li {
  margin-bottom: 5px;
}

@media (max-width: 768px) {
  .app-links {
    flex-direction: column;
  }
  
  h1 {
    font-size: 2em;
  }
  
  .welcome-card {
    padding: 30px 20px;
  }
}
</style>
