<template>
  <div class="app-container">
    <el-form :model="form" :rules="rules" ref="form" label-width="120px" size="small">
      <el-form-item label="链接名称" prop="name">
        <el-input v-model="form.name" placeholder="请输入链接名称"></el-input>
      </el-form-item>
      
      <el-form-item label="目标URL" prop="targetUrl">
        <el-input v-model="form.targetUrl" placeholder="请输入目标URL"></el-input>
      </el-form-item>
      
      <el-form-item label="链接类型">
        <el-radio-group v-model="form.linkType">
          <el-radio label="1">普通链接</el-radio>
          <el-radio label="2">下载链接</el-radio>
          <el-radio label="3">跳转链接</el-radio>
        </el-radio-group>
      </el-form-item>
      
      <el-form-item label="有效期">
        <el-date-picker
          v-model="form.validPeriod"
          type="daterange"
          range-separator="至"
          start-placeholder="开始日期"
          end-placeholder="结束日期">
        </el-date-picker>
      </el-form-item>
      
      <el-form-item label="备注">
        <el-input type="textarea" v-model="form.remark" placeholder="请输入备注信息"></el-input>
      </el-form-item>
      
      <el-form-item>
        <el-button type="primary" @click="onSubmit">生成链接</el-button>
        <el-button @click="onReset">重置</el-button>
      </el-form-item>
    </el-form>
    
    <!-- 生成结果展示 -->
    <div v-if="generatedLink" style="margin-top: 30px; padding: 20px; border: 1px solid #ebeef5; border-radius: 4px;">
      <div style="font-size: 16px; margin-bottom: 10px; font-weight: bold;">生成的监测链接：</div>
      <div style="display: flex; align-items: center;">
        <el-input v-model="generatedLink" readonly></el-input>
        <el-button type="primary" size="small" @click="copyLink" style="margin-left: 10px;">复制</el-button>
      </div>
      <div style="margin-top: 10px;">
        <img :src="qrcodeSrc" alt="二维码" style="width: 100px; height: 100px;">
        <div>二维码</div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LinkManagement',
  data() {
    return {
      form: {
        name: '',
        targetUrl: '',
        linkType: '1',
        validPeriod: '',
        remark: ''
      },
      rules: {
        name: [
          { required: true, message: '请输入链接名称', trigger: 'blur' }
        ],
        targetUrl: [
          { required: true, message: '请输入目标URL', trigger: 'blur' }
        ]
      },
      generatedLink: '',
      qrcodeSrc: '' // 二维码图片源，实际项目中可能需要生成二维码
    }
  },
  methods: {
    onSubmit() {
      this.$refs.form.validate((valid) => {
        if (valid) {
          // 模拟生成链接的逻辑
          this.generatedLink = `https://monitor.example.com/link/${Math.random().toString(36).substr(2, 8)}`
          this.qrcodeSrc = 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTAwIiBoZWlnaHQ9IjEwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCB3aWR0aD0iMTAwIiBoZWlnaHQ9IjEwMCIgZmlsbD0iI2YyZjJmMiIvPjx0ZXh0IHg9IjUwIiB5PSI1MCIgZm9udC1zaXplPSIxMiIgZmlsbD0iIzMzMyIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZHk9Ii4zZW0iPk9SIENvZGU8L3RleHQ+PC9zdmc+' // 占位符
          this.$message.success('链接生成成功')
        }
      })
    },
    onReset() {
      this.$refs.form.resetFields()
      this.generatedLink = ''
    },
    copyLink() {
      // 复制链接到剪贴板的逻辑
      this.$message.success('链接已复制到剪贴板')
    }
  }
}
</script>