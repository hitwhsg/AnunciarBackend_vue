<template>
  <el-tabs v-model="activeName" @tab-click="handleClick">
    <el-tab-pane label="监测链接生成" name="linkManagement">
      <LinkManagement />
    </el-tab-pane>
    <el-tab-pane label="监测链接数据监控" name="dataMonitoring">
      <DataMonitoring />
    </el-tab-pane>
  </el-tabs>
</template>

<script>
import LinkManagement from './linkManagement/index'
import DataMonitoring from './dataMonitoring/index'

export default {
  name: 'MonitorLink',
  components: { LinkManagement, DataMonitoring },
  data() {
    return {
      activeName: 'linkManagement'
    }
  },
  methods: {
    handleClick(tab, event) {
      // 可以在这里添加切换标签页时的逻辑
    }
  }
}
</script>