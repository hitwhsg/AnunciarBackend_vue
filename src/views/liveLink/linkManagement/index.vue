<template>
  <div class="app-container">
    <!-- 搜索表单 -->
    <el-form :inline="true" :model="searchForm" class="demo-form-inline" size="small">
      <el-form-item label="链接名称">
        <el-input v-model="searchForm.name" placeholder="请输入链接名称" clearable></el-input>
      </el-form-item>
      <el-form-item label="链接地址">
        <el-input v-model="searchForm.url" placeholder="请输入链接地址" clearable></el-input>
      </el-form-item>
      <el-form-item label="状态">
        <el-select v-model="searchForm.status" placeholder="请选择状态" clearable>
          <el-option label="启用" value="1"></el-option>
          <el-option label="禁用" value="0"></el-option>
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="onSearch">查询</el-button>
        <el-button @click="onReset">重置</el-button>
      </el-form-item>
    </el-form>

    <!-- 新增按钮 -->
    <div style="margin-bottom: 20px; text-align: right;">
      <el-button type="primary" size="small" @click="handleAdd">新增</el-button>
    </div>

    <!-- 数据表格 -->
    <el-table :data="tableData" style="width: 100%" v-loading="loading" border>
      <el-table-column prop="id" label="ID" width="80" align="center"></el-table-column>
      <el-table-column prop="encryptId" label="加密ID" width="120" align="center"></el-table-column>
      <el-table-column prop="name" label="链接名称" min-width="150"></el-table-column>
      <el-table-column prop="linkType" label="链接类型" width="100" align="center">
        <template slot-scope="scope">
          <el-tag :type="scope.row.linkType === '1' ? 'primary' : (scope.row.linkType === '2' ? 'success' : 'warning')">
            {{ scope.row.linkType === '1' ? '活链' : (scope.row.linkType === '2' ? '返回拦截' : '多开') }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column prop="fixedUrl" label="固定链接" min-width="200"></el-table-column>
      <el-table-column prop="taobaoUrl" label="淘宝链接" min-width="200"></el-table-column>
      <el-table-column prop="threshold" label="访问阈值" width="100" align="center"></el-table-column>
      <el-table-column prop="historyCount" label="历史访问次数" width="120" align="center"></el-table-column>
      <el-table-column prop="fallbackUrl" label="兜底链接" min-width="200"></el-table-column>
      <el-table-column prop="status" label="状态" width="80" align="center">
        <template slot-scope="scope">
          <el-tag :type="scope.row.status === '1' ? 'success' : 'danger'">
            {{ scope.row.status === '1' ? '启用' : '禁用' }}
          </el-tag>
        </template>
      </el-table-column>
      <el-table-column prop="remark" label="备注" min-width="150"></el-table-column>
      <el-table-column label="操作" width="200" align="center" fixed="right">
        <template slot-scope="scope">
          <el-button size="mini" type="primary" @click="handleEdit(scope.row)">编辑</el-button>
          <el-button size="mini" type="danger" @click="handleDelete(scope.row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页 -->
    <el-pagination
      @size-change="handleSizeChange"
      @current-change="handleCurrentChange"
      :current-page="currentPage"
      :page-sizes="[10, 20, 50, 100]"
      :page-size="pageSize"
      layout="total, sizes, prev, pager, next, jumper"
      :total="total"
      style="margin-top: 20px; text-align: center;">
    </el-pagination>

    <!-- 新增/编辑对话框 -->
    <el-dialog :title="dialogTitle" :visible.sync="dialogVisible" width="800px" @close="handleDialogClose">
      <el-form :model="form" :rules="rules" ref="form" label-width="140px" size="small">
        <el-row>
          <el-col :span="12">
            <el-form-item label="链接名称" prop="name">
              <el-input v-model="form.name" placeholder="请输入链接名称"></el-input>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="链接类型" prop="linkType">
              <el-select v-model="form.linkType" placeholder="请选择链接类型" @change="handleLinkTypeChange">
                <el-option label="活链" value="1"></el-option>
                <el-option label="返回拦截" value="2"></el-option>
                <el-option label="多开" value="3"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 活链类型表单 -->
        <div v-if="form.linkType === '1'">
          <el-row>
            <el-col :span="12">
              <el-form-item label="兜底链接" prop="fallbackUrl">
                <el-input v-model="form.fallbackUrl" placeholder="请输入兜底链接"></el-input>
              </el-form-item>
            </el-col>
            <el-col :span="12">
              <el-form-item label="兜底链接备注" prop="fallbackRemark">
                <el-input v-model="form.fallbackRemark" placeholder="请输入兜底链接备注"></el-input>
              </el-form-item>
            </el-col>
          </el-row>
          <el-row>
            <el-col :span="12">
              <el-form-item label="日重复跳转开关" prop="repeatJump">
                <el-radio-group v-model="form.repeatJump">
                  <el-radio label="0">关闭</el-radio>
                  <el-radio label="1">开启</el-radio>
                </el-radio-group>
              </el-form-item>
            </el-col>
            <el-col :span="12">
              <el-form-item label="默认阈值" prop="defaultThreshold">
                <el-input-number v-model="form.defaultThreshold" :min="0" :max="999999" label="请输入默认阈值"></el-input-number>
              </el-form-item>
            </el-col>
          </el-row>
          <el-row>
            <el-col :span="12">
              <el-form-item label="重置类型" prop="resetType">
                <el-radio-group v-model="form.resetType">
                  <el-radio label="0">不重置</el-radio>
                  <el-radio label="1">每天重置</el-radio>
                </el-radio-group>
              </el-form-item>
            </el-col>
            <el-col :span="12">
              <el-form-item label="链接状态" prop="status">
                <el-radio-group v-model="form.status">
                  <el-radio label="1">上架</el-radio>
                  <el-radio label="0">下架</el-radio>
                </el-radio-group>
              </el-form-item>
            </el-col>
          </el-row>
          <el-row>
            <el-col :span="12">
              <el-form-item label="子链接访问策略" prop="accessStrategy">
                <el-select v-model="form.accessStrategy" placeholder="请选择子链接访问策略">
                  <el-option label="按列表随机" value="1"></el-option>
                  <el-option label="按列表循环" value="2"></el-option>
                  <el-option label="按排序优先级顺序" value="3"></el-option>
                </el-select>
              </el-form-item>
            </el-col>
          </el-row>
        </div>

        <!-- 返回拦截类型表单 -->
        <div v-else-if="form.linkType === '2'">
          <el-row>
            <el-col :span="12">
              <el-form-item label="目标链接" prop="targetUrl">
                <el-input v-model="form.targetUrl" placeholder="请输入目标链接"></el-input>
              </el-form-item>
            </el-col>
            <el-col :span="12">
              <el-form-item label="目标链接备注" prop="targetRemark">
                <el-input v-model="form.targetRemark" placeholder="请输入目标链接备注"></el-input>
              </el-form-item>
            </el-col>
          </el-row>
          <el-row>
            <el-col :span="12">
              <el-form-item label="兜底链接" prop="fallbackUrl">
                <el-input v-model="form.fallbackUrl" placeholder="请输入兜底链接"></el-input>
              </el-form-item>
            </el-col>
            <el-col :span="12">
              <el-form-item label="兜底链接备注" prop="fallbackRemark">
                <el-input v-model="form.fallbackRemark" placeholder="请输入兜底链接备注"></el-input>
              </el-form-item>
            </el-col>
          </el-row>
          <el-row>
            <el-col :span="12">
              <el-form-item label="日重复跳转开关" prop="repeatJump">
                <el-radio-group v-model="form.repeatJump">
                  <el-radio label="0">关闭</el-radio>
                  <el-radio label="1">开启</el-radio>
                </el-radio-group>
              </el-form-item>
            </el-col>
            <el-col :span="12">
              <el-form-item label="默认阈值" prop="defaultThreshold">
                <el-input-number v-model="form.defaultThreshold" :min="0" :max="999999" label="请输入默认阈值"></el-input-number>
              </el-form-item>
            </el-col>
          </el-row>
          <el-row>
            <el-col :span="12">
              <el-form-item label="重置类型" prop="resetType">
                <el-radio-group v-model="form.resetType">
                  <el-radio label="0">不重置</el-radio>
                  <el-radio label="1">每天重置</el-radio>
                </el-radio-group>
              </el-form-item>
            </el-col>
            <el-col :span="12">
              <el-form-item label="链接状态" prop="status">
                <el-radio-group v-model="form.status">
                  <el-radio label="1">上架</el-radio>
                  <el-radio label="0">下架</el-radio>
                </el-radio-group>
              </el-form-item>
            </el-col>
          </el-row>
          <el-row>
            <el-col :span="12">
              <el-form-item label="子链接访问策略" prop="accessStrategy">
                <el-select v-model="form.accessStrategy" placeholder="请选择子链接访问策略">
                  <el-option label="按列表随机" value="1"></el-option>
                  <el-option label="按列表循环" value="2"></el-option>
                  <el-option label="按排序优先级顺序" value="3"></el-option>
                </el-select>
              </el-form-item>
            </el-col>
          </el-row>
        </div>

        <!-- 子链接配置表格 -->
        <el-form-item label="子链接配置">
          <div style="width: 100%">
            <div style="margin-bottom: 10px;">
              <el-button type="primary" size="small" @click="addSubLink">添加子链接</el-button>
              <el-button type="success" size="small" @click="downloadTemplate">下载表格模板</el-button>
              <el-button type="warning" size="small" @click="uploadTable">上传表格</el-button>
            </div>
            <el-table :data="form.subLinks" border>
              <el-table-column label="排序" width="80">
                <template slot-scope="scope">
                  <el-input-number v-model="scope.row.sort" :min="1" size="small"></el-input-number>
                </template>
              </el-table-column>
              <el-table-column label="子链接地址" min-width="200">
                <template slot-scope="scope">
                  <el-input v-model="scope.row.url" placeholder="请输入子链接地址" size="small"></el-input>
                </template>
              </el-table-column>
              <el-table-column label="访问阈值" width="120">
                <template slot-scope="scope">
                  <el-input-number v-model="scope.row.threshold" :min="0" size="small"></el-input-number>
                </template>
              </el-table-column>
              <el-table-column label="子链接备注" min-width="150">
                <template slot-scope="scope">
                  <el-input v-model="scope.row.remark" placeholder="请输入子链接备注" size="small"></el-input>
                </template>
              </el-table-column>
              <el-table-column label="当日访问pv" width="100" align="center">
                <template slot-scope="scope">{{ scope.row.todayPv || 0 }}</template>
              </el-table-column>
              <el-table-column label="当日访问uv" width="100" align="center">
                <template slot-scope="scope">{{ scope.row.todayUv || 0 }}</template>
              </el-table-column>
              <el-table-column label="历史访问pv" width="100" align="center">
                <template slot-scope="scope">{{ scope.row.historyPv || 0 }}</template>
              </el-table-column>
              <el-table-column label="操作" width="80" align="center">
                <template slot-scope="scope">
                  <el-button type="danger" size="mini" @click="removeSubLink(scope.$index)">删除</el-button>
                </template>
              </el-table-column>
            </el-table>
          </div>
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="dialogVisible = false">关 闭</el-button>
        <el-button type="primary" @click="submitForm">保 存</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: 'LinkManagement',
  data() {
    return {
      searchForm: {
        name: '',
        url: '',
        status: ''
      },
      tableData: [],
      loading: false,
      currentPage: 1,
      pageSize: 10,
      total: 0,
      dialogVisible: false,
      dialogTitle: '',
      form: {
        id: null,
        name: '',
        linkType: '1', // 1: 活链, 2: 返回拦截, 3: 多开
        targetUrl: '', // 目标链接（返回拦截类型）
        targetRemark: '', // 目标链接备注（返回拦截类型）
        fallbackUrl: '', // 兜底链接
        fallbackRemark: '', // 兜底链接备注
        repeatJump: '0', // 日重复跳转开关 0:关闭 1:开启
        defaultThreshold: 0, // 默认阈值
        resetType: '1', // 重置类型 0:不重置 1:每天重置
        status: '1', // 链接状态 1:上架 0:下架
        accessStrategy: '3', // 子链接访问策略 1:按列表随机 2:按列表循环 3:按排序优先级顺序
        subLinks: [] // 子链接配置
      },
      rules: {
        name: [
          { required: true, message: '请输入链接名称', trigger: 'blur' }
        ],
        linkType: [
          { required: true, message: '请选择链接类型', trigger: 'change' }
        ],
        fallbackUrl: [
          { required: true, message: '请输入兜底链接', trigger: 'blur' }
        ],
        targetUrl: [
          { required: true, message: '请输入目标链接', trigger: 'blur' }
        ]
      }
    }
  },
  created() {
    this.fetchData()
  },
  methods: {
    // 获取数据
    fetchData() {
      this.loading = true
      // 模拟数据请求
      setTimeout(() => {
        // 模拟返回数据
        this.tableData = [
          {
            id: 1,
            encryptId: 'A1B2C3D4',
            name: '示例活链1',
            linkType: '1',
            fixedUrl: 'https://example.com/fixed1',
            taobaoUrl: 'https://taobao.com/item1',
            threshold: 1000,
            historyCount: 1200,
            fallbackUrl: 'https://fallback.com/1',
            status: '1',
            remark: '这是一个示例活链链接'
          },
          {
            id: 2,
            encryptId: 'E5F6G7H8',
            name: '返回拦截示例',
            linkType: '2',
            targetUrl: 'https://target.com/1',
            targetRemark: '目标链接备注',
            fallbackUrl: 'https://fallback.com/2',
            fallbackRemark: '兜底链接备注',
            repeatJump: '0',
            defaultThreshold: 500,
            resetType: '1',
            status: '1',
            accessStrategy: '3',
            subLinks: [
              {
                sort: 1,
                url: 'https://sub1.com',
                threshold: 100,
                remark: '子链接1',
                todayPv: 10,
                todayUv: 5,
                historyPv: 100
              }
            ]
          }
        ]
        this.total = 2
        this.loading = false
      }, 500)
    },
    // 查询
    onSearch() {
      this.currentPage = 1
      this.fetchData()
    },
    // 重置
    onReset() {
      this.searchForm = {
        name: '',
        url: '',
        status: ''
      }
      this.currentPage = 1
      this.fetchData()
    },
    // 新增
    handleAdd() {
      this.dialogTitle = '新增活链链接'
      this.form = {
        id: null,
        name: '',
        linkType: '1',
        targetUrl: '',
        targetRemark: '',
        fallbackUrl: '',
        fallbackRemark: '',
        repeatJump: '0',
        defaultThreshold: 0,
        resetType: '1',
        status: '1',
        accessStrategy: '3',
        subLinks: []
      }
      this.dialogVisible = true
    },
    // 编辑
    handleEdit(row) {
      this.dialogTitle = '编辑活链链接'
      this.form = { ...row }
      // 确保subLinks是一个数组
      if (!this.form.subLinks) {
        this.form.subLinks = []
      }
      this.dialogVisible = true
    },
    // 删除
    // 删除
    handleDelete(row) {
      this.$confirm('此操作将永久删除该活链链接, 是否继续?', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        // 调用删除接口
        this.$http.post('/api/liveLink/delete', { id: row.id })
          .then(response => {
            if (response.data.success) {
              this.$message.success('删除成功')
              this.fetchData()
            } else {
              this.$message.error(response.data.message || '删除失败')
            }
          })
          .catch(error => {
            this.$message.error('删除失败: ' + (error.message || '未知错误'))
          })
      }).catch(() => {
        this.$message.info('已取消删除')
      })
    },
    // 提交表单
        submitForm() {
          this.$refs.form.validate((valid) => {
            if (valid) {
              // 根据是否有id判断是新增还是编辑
              if (this.form.id) {
                // 编辑
                this.updateLiveLink()
              } else {
                // 新增
                this.addLiveLink()
              }
            }
          })
        },
        // 新增活链链接
        addLiveLink() {
          // 显示加载状态
          const loading = this.$loading({
            lock: true,
            text: '保存中...',
            spinner: 'el-icon-loading',
            background: 'rgba(0, 0, 0, 0.7)'
          })
          
          // 调用新增接口
          this.$http.post('/api/liveLink/add', this.form)
            .then(response => {
              loading.close()
              if (response.data.success) {
                this.$message.success('新增成功')
                this.dialogVisible = false
                this.fetchData()
              } else {
                this.$message.error(response.data.message || '新增失败')
              }
            })
            .catch(error => {
              loading.close()
              this.$message.error('新增失败: ' + (error.message || '未知错误'))
            })
        },
        // 更新活链链接
        updateLiveLink() {
          // 显示加载状态
          const loading = this.$loading({
            lock: true,
            text: '保存中...',
            spinner: 'el-icon-loading',
            background: 'rgba(0, 0, 0, 0.7)'
          })
          
          // 调用更新接口
          this.$http.post('/api/liveLink/update', this.form)
            .then(response => {
              loading.close()
              if (response.data.success) {
                this.$message.success('更新成功')
                this.dialogVisible = false
                this.fetchData()
              } else {
                this.$message.error(response.data.message || '更新失败')
              }
            })
            .catch(error => {
              loading.close()
              this.$message.error('更新失败: ' + (error.message || '未知错误'))
            })
        },
    // 关闭对话框
    handleDialogClose() {
      this.$refs.form.resetFields()
    },
    // 分页相关
    handleSizeChange(val) {
      this.pageSize = val
      this.currentPage = 1
      this.fetchData()
    },
    handleCurrentChange(val) {
      this.currentPage = val
      this.fetchData()
    },
    // 链接类型改变
    handleLinkTypeChange(value) {
      // 可以在这里添加链接类型改变时的逻辑
      console.log('链接类型改变为:', value)
    },
    // 添加子链接
    addSubLink() {
      this.form.subLinks.push({
        sort: this.form.subLinks.length + 1,
        url: '',
        threshold: 0,
        remark: '',
        todayPv: 0,
        todayUv: 0,
        historyPv: 0
      })
    },
    // 删除子链接
    removeSubLink(index) {
      this.form.subLinks.splice(index, 1)
      // 重新排序
      this.form.subLinks.forEach((item, idx) => {
        item.sort = idx + 1
      })
    },
    // 下载模板
    downloadTemplate() {
      this.$message.info('下载表格模板功能待实现')
    },
    // 上传表格
    uploadTable() {
      this.$message.info('上传表格功能待实现')
    }
  }
}
</script>