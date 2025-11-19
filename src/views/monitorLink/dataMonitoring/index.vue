<template>
  <div class="app-container">
    <div style="margin-bottom: 20px">
      <el-form :inline="true" :model="searchForm" class="demo-form-inline" size="small">
        <el-form-item label="链接名称">
          <el-input v-model="searchForm.name" placeholder="请输入链接名称"></el-input>
        </el-form-item>
        <el-form-item label="创建时间">
          <el-date-picker
            v-model="searchForm.createTime"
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
          <div slot="header">总生成数</div>
          <div style="font-size: 24px; text-align: center; color: #409EFF">1,234</div>
        </el-card>
      </el-col>
      <el-col :span="6">
        <el-card>
          <div slot="header">总点击数</div>
          <div style="font-size: 24px; text-align: center; color: #67C23A">5,678</div>
        </el-card>
      </el-col>
      <el-col :span="6">
        <el-card>
          <div slot="header">平均点击率</div>
          <div style="font-size: 24px; text-align: center; color: #E6A23C">45.9%</div>
        </el-card>
      </el-col>
      <el-col :span="6">
        <el-card>
          <div slot="header">转化次数</div>
          <div style="font-size: 24px; text-align: center; color: #F56C6C">1,024</div>
        </el-card>
      </el-col>
    </el-row>
    
    <!-- 图表展示 -->
    <el-row :gutter="15" style="margin-bottom: 20px">
      <el-col :span="24">
        <el-card>
          <div slot="header">数据趋势图</div>
          <div style="height: 300px">
            <!-- 这里可以集成 ECharts 或其他图表库 -->
            <div style="height: 100%; display: flex; align-items: center; justify-content: center; background-color: #f5f7fa">
              数据趋势图占位符
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>
    
    <!-- 表格数据 -->
    <el-table :data="tableData" style="width: 100%" v-loading="loading">
      <el-table-column prop="id" label="ID" width="80"></el-table-column>
      <el-table-column prop="name" label="链接名称"></el-table-column>
      <el-table-column prop="generatedUrl" label="生成链接"></el-table-column>
      <el-table-column prop="clickCount" label="点击次数"></el-table-column>
      <el-table-column prop="conversionCount" label="转化次数"></el-table-column>
      <el-table-column prop="conversionRate" label="转化率"></el-table-column>
      <el-table-column prop="creator" label="创建人"></el-table-column>
      <el-table-column prop="createTime" label="创建时间"></el-table-column>
    </el-table>
    
    <!-- 分页 -->
    <el-pagination
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
      :current-page="currentPage"
      :page-sizes="[10, 20, 50, 100]"
      :page-size="pageSize"
      layout="total, sizes, prev, pager, next, jumper"
      :total="total">
    </el-pagination>
  </div>
</template>

<script>
export default {
  name: 'DataMonitoring',
  data() {
    return {
      searchForm: {
        name: '',
        createTime: ''
      },
      tableData: [
        // 示例数据
        {
          id: 1,
          name: '示例监测链接1',
          generatedUrl: 'https://monitor.example.com/link/abc123',
          clickCount: 123,
          conversionCount: 12,
          conversionRate: '9.8%',
          creator: '管理员',
          createTime: '2023-01-01'
        }
      ],
      loading: false,
      currentPage: 1,
      pageSize: 10,
      total: 0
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
        createTime: ''
      }
    },
    handleSizeChange(val) {
      this.pageSize = val
      // 重新加载数据
      console.log('每页条数改变:', val)
    },
    handleCurrentChange(val) {
      this.currentPage = val
      // 重新加载数据
      console.log('当前页改变:', val)
    }
  }
}
</script>