<template>
  <el-config-provider :locale="zhCn">
    <div class="app-container">
      <!-- 可收缩侧边栏 -->
      <aside 
        class="sidebar" 
        :class="{ collapsed: sidebarCollapsed }"
        @mouseenter="onSidebarHover(true)"
        @mouseleave="onSidebarHover(false)"
      >
        <!-- Logo区域 -->
        <div class="logo">
          <el-icon :size="28"><View /></el-icon>
          <transition name="fade">
            <h1 v-show="!sidebarCollapsed">OCT诊断系统</h1>
          </transition>
        </div>
        
        <!-- 折叠按钮 -->
        <div class="collapse-btn" @click="toggleSidebar">
          <el-icon :size="16">
            <ArrowLeft v-if="!sidebarCollapsed" />
            <ArrowRight v-else />
          </el-icon>
        </div>
        
        <!-- 模型状态 -->
        <div class="model-status">
          <el-tag :type="modelLoaded ? 'success' : 'info'" size="default">
            <el-icon><Connection /></el-icon>
            <span v-show="!sidebarCollapsed" class="status-text">
              {{ modelLoaded ? `${modelStore.activeModel?.name || '模型就绪'}` : '待加载模型' }}
            </span>
          </el-tag>
        </div>
        
        <!-- 导航菜单 -->
        <el-menu
          :default-active="activeMenu"
          class="nav-menu"
          :collapse="sidebarCollapsed"
          :collapse-transition="false"
          router
        >
          <!-- 训练模块 -->
          <div class="menu-group-title" v-show="!sidebarCollapsed">模型训练</div>
          <el-menu-item index="/dataset">
            <el-icon><FolderOpened /></el-icon>
            <template #title>数据集管理</template>
          </el-menu-item>
          <el-menu-item index="/task">
            <el-icon><Setting /></el-icon>
            <template #title>任务配置</template>
          </el-menu-item>
          <el-menu-item index="/training">
            <el-icon><VideoPlay /></el-icon>
            <template #title>模型训练</template>
          </el-menu-item>
          <el-menu-item index="/evaluation">
            <el-icon><DataAnalysis /></el-icon>
            <template #title>模型评估</template>
          </el-menu-item>
          <el-menu-item index="/model">
            <el-icon><Cpu /></el-icon>
            <template #title>模型管理</template>
          </el-menu-item>
          
          <!-- 推理模块 -->
          <div class="menu-group-title" v-show="!sidebarCollapsed">模型推理</div>
          <el-menu-item index="/diagnosis">
            <el-icon><FirstAidKit /></el-icon>
            <template #title>单张诊断</template>
          </el-menu-item>
          <el-menu-item index="/batch">
            <el-icon><Files /></el-icon>
            <template #title>批量分析</template>
          </el-menu-item>
          <el-menu-item index="/compare">
            <el-icon><Switch /></el-icon>
            <template #title>对比分析</template>
          </el-menu-item>
          <el-menu-item index="/similarity">
            <el-icon><Search /></el-icon>
            <template #title>相似检索</template>
          </el-menu-item>
          
          <!-- 系统模块 -->
          <div class="menu-group-title" v-show="!sidebarCollapsed">系统管理</div>
          <el-menu-item index="/history">
            <el-icon><Clock /></el-icon>
            <template #title>历史记录</template>
          </el-menu-item>
          <el-menu-item index="/logs">
            <el-icon><Document /></el-icon>
            <template #title>系统日志</template>
          </el-menu-item>
        </el-menu>
      </aside>
      
      <!-- 主内容区 -->
      <main class="main-content">
        <router-view />
      </main>
    </div>
  </el-config-provider>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { ArrowLeft, ArrowRight } from '@element-plus/icons-vue'
import zhCn from 'element-plus/dist/locale/zh-cn.mjs'
import { useModelStore } from '@/stores/model'

const route = useRoute()
const modelStore = useModelStore()

// 侧边栏状态
const sidebarCollapsed = ref(true)  // 默认折叠
const sidebarPinned = ref(false)    // 是否固定展开

const activeMenu = computed(() => route.path)
const modelLoaded = computed(() => modelStore.loaded)
const currentClasses = computed(() => modelStore.currentClasses)

// 切换侧边栏
function toggleSidebar() {
  sidebarPinned.value = !sidebarPinned.value
  if (sidebarPinned.value) {
    sidebarCollapsed.value = false
  }
}

// 悬停处理
function onSidebarHover(isHovering) {
  if (!sidebarPinned.value) {
    sidebarCollapsed.value = !isHovering
  }
}

onMounted(() => {
  modelStore.checkStatus()
  modelStore.loadActiveModel()
})
</script>

<style lang="scss">
.app-container {
  display: flex;
  min-height: 100vh;
  background: var(--bg-color, #f0f2f5);
}

.sidebar {
  position: fixed;
  left: 0;
  top: 0;
  height: 100vh;
  width: 200px;
  background: linear-gradient(180deg, #1e3a5f 0%, #2c5282 100%);
  color: white;
  display: flex;
  flex-direction: column;
  padding: 12px 10px;
  box-shadow: 2px 0 12px rgba(0, 0, 0, 0.15);
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: 1000;
  overflow: hidden;
  
  &.collapsed {
    width: 56px;
    padding: 12px 6px;
    
    .logo h1 {
      opacity: 0;
      width: 0;
    }
    
    .menu-group-title {
      opacity: 0;
      height: 0;
      margin: 0;
      padding: 0;
    }
    
    .model-status .status-text {
      display: none;
    }
    
    .model-status .el-tag {
      padding: 4px 8px;
    }
  }
  
  .logo {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 6px 4px 12px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    min-height: 44px;
    
    h1 {
      font-size: 14px;
      font-weight: 600;
      margin: 0;
      white-space: nowrap;
      transition: opacity 0.3s, width 0.3s;
    }
  }
  
  .collapse-btn {
    position: absolute;
    right: -12px;
    top: 24px;
    width: 24px;
    height: 24px;
    background: white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
    color: #1e3a5f;
    transition: transform 0.2s;
    z-index: 10;
    
    &:hover {
      transform: scale(1.1);
    }
  }
  
  .model-status {
    padding: 12px 0;
    display: flex;
    justify-content: center;
    
    .el-tag {
      display: flex;
      align-items: center;
      gap: 4px;
      transition: padding 0.3s;
    }
    
    .status-text {
      white-space: nowrap;
    }
  }
  
  .menu-group-title {
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    color: rgba(255, 255, 255, 0.5);
    padding: 10px 8px 4px;
    margin-top: 2px;
    transition: opacity 0.3s, height 0.3s, margin 0.3s, padding 0.3s;
    white-space: nowrap;
    overflow: hidden;
  }
  
  .nav-menu {
    background: transparent;
    border: none;
    flex: 1;
    overflow-y: auto;
    overflow-x: hidden;
    
    &:not(.el-menu--collapse) {
      width: 100%;
    }
    
    .el-menu-item {
      color: rgba(255, 255, 255, 0.8);
      border-radius: 6px;
      margin: 1px 0;
      height: 38px;
      line-height: 38px;
      
      &:hover {
        background: rgba(255, 255, 255, 0.1);
        color: white;
      }
      
      &.is-active {
        background: rgba(255, 255, 255, 0.2);
        color: white;
      }
      
      .el-icon {
        font-size: 18px;
      }
    }
    
    // 折叠时的tooltip
    &.el-menu--collapse .el-menu-item {
      padding: 0 !important;
      justify-content: center;
      
      .el-icon {
        margin: 0;
      }
    }
  }
  
  .class-legend {
    margin-top: auto;
    padding-top: 8px;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    
    h3 {
      font-size: 9px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      margin-bottom: 4px;
      opacity: 0.6;
    }
    
    .legend-item {
      display: flex;
      align-items: center;
      gap: 4px;
      font-size: 10px;
      margin: 2px 0;
      opacity: 0.85;
      white-space: nowrap;
      
      .dot {
        width: 6px;
        height: 6px;
        border-radius: 50%;
        flex-shrink: 0;
      }
    }
  }
}

.main-content {
  flex: 1;
  margin-left: 56px;
  padding: 16px 20px;
  min-height: 100vh;
  transition: margin-left 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  overflow-x: hidden;
  max-width: calc(100vw - 56px);
}

// 当侧边栏展开时调整主内容区
.sidebar:not(.collapsed) + .main-content {
  margin-left: 200px;
  max-width: calc(100vw - 200px);
}

// 过渡动画
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

// 响应式
@media (max-width: 1024px) {
  .sidebar {
    &:not(:hover):not(.pinned) {
      width: 56px;
    }
  }
  
  .main-content {
    margin-left: 56px;
    padding: 12px;
  }
}
</style>
