<template>
  <div class="app-container">
    <div style="margin-bottom: 20px">
      <el-form :inline="true" :model="searchForm" class="demo-form-inline" size="small">
        <el-form-item label="链接名称">
          <el-input v-model="searchForm.name" placeholder="请输入链接名称"></el-input>
        </el-form-item>
        <el-form-item label="统计时间">
          <el-date-picker
            v-model="searchForm.dateRange"
            type="daterange"
            range-separator="至"
            start-placeholder="开始日期"
            end-placeholder="结束日期">
          </el-date-picker>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="onSearch">查询</el-button>
          <el-button @click="onReset">重置</el-button>
        </el-form-item>
      </el-form>
    </div>
    
    <!-- 数据统计卡片 -->
    <el-row :gutter="15" style="margin-bottom: 20px">
      <el-col :span="6">
        <el-card>
          <div slot="header">总点击数</div>
          <div style="font-size: 24px; text-align: center; color: #409EFF">12,345</div>
        </el-card>
      </el-col>
      <el-col :span="6">
        <el-card>
          <div slot="header">总访客数</div>
          <div style="font-size: 24px; text-align: center; color: #67C23A">8,765</div>
        </el-card>
      </el-col>
      <el-col :span="6">
        <el-card>
          <div slot="header">点击率</div>
          <div style="font-size: 24px; text-align: center; color: #E6A23C">15.6%</div>
        </el-card>
      </el-col>
      <el-col :span="6">
        <el-card>
          <div slot="header">转化率</div>
          <div style="font-size: 24px; text-align: center; color: #F56C6C">3.2%</div>
        </el-card>
      </el-col>
    </el-row>
    
    <!-- 图表展示 -->
    <el-row :gutter="15">
      <el-col :span="12">
        <el-card>
          <div slot="header">点击趋势图</div>
          <div style="height: 300px">
            <!-- 这里可以集成 ECharts 或其他图表库 -->
            <div style="height: 100%; display: flex; align-items: center; justify-content: center; background-color: #f5f7fa">
              点击趋势图占位符
            </div>
          </div>
        </el-card>
      </el-col>
      <el-col :span="12">
        <el-card>
          <div slot="header">访客来源</div>
          <div style="height: 300px">
            <!-- 这里可以集成 ECharts 或其他图表库 -->
            <div style="height: 100%; display: flex; align-items: center; justify-content: center; background-color: #f5f7fa">
              访客来源图占位符
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script>
export default {
  name: 'DataMonitoring',
  data() {
    return {
      searchForm: {
        name: '',
        dateRange: ''
      }
    }
  },
  methods: {
    onSearch() {
      // 执行搜索逻辑
      console.log('执行搜索:', this.searchForm)
    },
    onReset() {
      // 重置搜索条件
      this.searchForm = {
        name: '',
        dateRange: ''
      }
    }
  }
}
</script>