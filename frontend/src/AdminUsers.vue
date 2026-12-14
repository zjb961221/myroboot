<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { apiErrorMessage, showToast } from './uiFeedback'

const apiBase = import.meta.env.VITE_API_BASE || '/api'
const token = localStorage.getItem('support_token') || ''
const users = ref([])
const editing = ref(null)
const formOpen = ref(false)
const saving = ref(false)
const query = ref('')
const roleFilter = ref('')
const page = ref(1)
const pageSize = 20
const filtered = computed(() => users.value.filter(u => (!roleFilter.value || u.role === roleFilter.value) && [u.username,u.email,u.display_name,u.mine_name,u.phone].some(v => String(v ?? '').toLowerCase().includes(query.value.trim().toLowerCase()))))
const pageCount = computed(() => Math.max(1, Math.ceil(filtered.value.length / pageSize)))
const visibleUsers = computed(() => filtered.value.slice((page.value-1)*pageSize,page.value*pageSize))
watch([query,roleFilter],()=>{page.value=1})
watch(pageCount,n=>{page.value=Math.min(page.value,n)})
function addUser(){ reset(); formOpen.value=true }
function cancelEdit(){ if(!saving.value){reset();formOpen.value=false} }
const importing = ref(false)
const importResult = ref(null)
const form = ref({ username:'', email:'', password:'', displayName:'', mineName:'', phone:'', role:'customer', enabled:true })
const error = ref('')

function headers() {
  return { 'Content-Type':'application/json', Authorization:`Bearer ${token}` }
}

async function load() {
  const r = await fetch(`${apiBase}/admin/users`, { headers:{ Authorization:`Bearer ${token}` } })
  if (!r.ok) throw new Error(await apiErrorMessage(r, '用户列表加载失败'))
  users.value = await r.json()
}

function reset() {
  editing.value = null
  form.value = { username:'', email:'', password:'', displayName:'', mineName:'', phone:'', role:'customer', enabled:true }
  error.value = ''
}

function edit(u) {
  formOpen.value = true
  error.value = ''
  editing.value = u.id
  form.value = {
    username:u.username,
    email:u.email || '',
    password:'',
    displayName:u.display_name || '',
    mineName:u.role === 'processor' ? '' : (u.mine_name || ''),
    phone:u.phone || '',
    role:u.role || 'customer',
    enabled:u.enabled === 1 || u.enabled === true
  }
}

function validate() {
  const f = form.value
  if (f.role !== 'processor' && !f.mineName.trim()) return '请填写煤矿名称'
  if (!f.displayName.trim()) return '请填写姓名'
  if (!f.phone.trim()) return '请填写手机'
  if (!f.email.trim()) return '请填写邮箱'
  if (!f.username.trim()) return '请填写账号'
  if (!editing.value && !f.password) return '请填写初始密码'
  return ''
}

async function save() {
  if(saving.value) return
  error.value = ''
  const msg = validate()
  if (msg) { error.value = msg; return }
  saving.value = true
  try {
    const processor = form.value.role === 'processor'
    const url = processor
      ? (editing.value ? `${apiBase}/admin/processors/${editing.value}` : `${apiBase}/admin/processors`)
      : (editing.value ? `${apiBase}/admin/users/${editing.value}` : `${apiBase}/admin/users`)
    const r = await fetch(url, {
      method: editing.value ? 'PUT' : 'POST',
      headers: headers(),
      body: JSON.stringify(form.value)
    })
    if (!r.ok) throw new Error(await apiErrorMessage(r, '用户保存失败'))
    showToast(editing.value ? '用户资料已更新' : '用户已创建', 'success')
    reset()
    formOpen.value = false
    await load()
  } catch (e) {
    error.value = e.message || '用户保存失败'
  } finally { saving.value = false }
}

async function importUsers(event) {
  const file = event.target.files?.[0]
  if (!file) return
  importing.value = true
  importResult.value = null
  try {
    const fd = new FormData()
    fd.append('file', file)
    const r = await fetch(`${apiBase}/admin/users/import`, {
      method: 'POST',
      headers: { Authorization:`Bearer ${token}` },
      body: fd
    })
    if (!r.ok) throw new Error(await apiErrorMessage(r, '用户导入失败'))
    importResult.value = await r.json()
    if (importResult.value.errors?.length) {
      showToast('部分数据未导入，请查看错误明细', 'warning')
    } else {
      showToast(`导入完成：新增 ${importResult.value.created}，更新 ${importResult.value.updated}`, 'success')
    }
    await load()
  } catch (e) {
    showToast(e.message || '用户导入失败')
  } finally {
    importing.value = false
    event.target.value = ''
  }
}

function roleText(role) { return { customer:'客户', admin:'管理员', processor:'处理人员' }[role] || role }

onMounted(() => load().catch(e => showToast(e.message)))
</script>

<template>
  <main class="page">
    <header>
      <div><span>MYROBOOT ADMIN</span><h1>用户维护</h1><p>维护客户、管理员和处理人员账号。处理人员仅能访问分配给自己的工单。</p></div>
      <a href="/admin">返回管理后台</a>
    </header>

    <section class="import-panel panel">
      <div>
        <h2>Excel 批量导入客户</h2>
        <p>Excel 导入仍用于客户账号；处理人员建议单独创建并配置真实邮箱。</p>
      </div>
      <div class="import-actions">
        <a class="download" href="/api/templates/mine-users.xlsx" download="煤矿用户导入模板.xlsx">下载 Excel 模板</a>
        <label class="upload">{{ importing ? '导入中...' : '选择 Excel 导入' }}<input type="file" accept=".xlsx,.xls" :disabled="importing" @change="importUsers" /></label>
      </div>
      <div v-if="importResult" class="result">
        <strong>导入结果：新增 {{ importResult.created }}，更新 {{ importResult.updated }}</strong>
        <div v-if="importResult.errors?.length" class="errors"><div v-for="item in importResult.errors" :key="item">{{ item }}</div></div>
      </div>
    </section>

    <section class="layout">
      <div v-if="formOpen" class="user-modal" @click.self="cancelEdit"><section class="panel user-dialog" role="dialog" aria-modal="true" aria-label="用户资料">
        <h2>{{ editing ? '编辑用户' : '新增用户' }}</h2>
        <div class="grid">
          <label v-if="form.role !== 'processor'">煤矿名称 <em>*</em><input v-model="form.mineName" /></label>
          <label>姓名 <em>*</em><input v-model="form.displayName" /></label>
          <label>手机 <em>*</em><input v-model="form.phone" /></label>
          <label>邮箱 <em>*</em><input v-model="form.email" type="email" /></label>
          <label>账号 <em>*</em><input v-model="form.username" /></label>
          <label>{{ editing ? '新密码（留空不修改）' : '密码 *' }}<input v-model="form.password" type="password" /></label>
          <label>角色<select v-model="form.role"><option value="customer">客户</option><option value="processor">处理人员</option><option value="admin">管理员</option></select></label>
        </div>
        <div v-if="form.role==='processor'" class="role-tip">处理人员权限：只能查看和处理分配给自己的工单，可填写处理记录、上传处理附件和提交解决回执；不能管理用户、问题库、日志、工单分配或删除工单。</div>
        <label class="check"><input v-model="form.enabled" type="checkbox" /> 启用账号</label>
        <div v-if="error" class="error"><strong>请检查填写内容</strong><span>{{ error }}</span></div>
        <div class="actions"><button class="primary" :disabled="saving" @click="save">{{saving?'保存中…':'保存'}}</button><button :disabled="saving" @click="cancelEdit">取消</button></div>
      </section></div>

      <div class="panel list">
        <div class="user-toolbar"><h2>现有用户（{{users.length}}）</h2><button class="primary" @click="addUser">＋ 新增用户</button></div><div class="user-filters"><input v-model="query" aria-label="搜索用户" placeholder="搜索账号、姓名、煤矿、邮箱、手机"/><select v-model="roleFilter" aria-label="角色筛选"><option value="">全部角色</option><option value="customer">客户</option><option value="processor">处理人员</option><option value="admin">管理员</option></select></div><div class="user-table-wrap"><table>
          <thead><tr><th>账号</th><th>邮箱</th><th>姓名</th><th>煤矿</th><th>手机</th><th>角色</th><th>状态</th><th>操作</th></tr></thead>
          <tbody><tr v-for="u in visibleUsers" :key="u.id"><td>{{u.username}}</td><td>{{u.email||'-'}}</td><td>{{u.display_name||'-'}}</td><td>{{u.role==='processor'?'技术支持团队':(u.mine_name||'-')}}</td><td>{{u.phone||'-'}}</td><td><span class="user-role">{{roleText(u.role)}}</span></td><td><span :class="['user-status', {enabled:u.enabled===1||u.enabled===true}]">{{u.enabled===1||u.enabled===true?'已启用':'已停用'}}</span></td><td><button @click="edit(u)">编辑</button></td></tr></tbody>
        </table></div><p v-if="!filtered.length" class="empty">没有符合条件的用户</p><div class="user-pagination"><span>共 {{filtered.length}} 条 · {{page}} / {{pageCount}} 页</span><button :disabled="page<=1" @click="page--">上一页</button><button :disabled="page>=pageCount" @click="page++">下一页</button></div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.page{max-width:1200px;margin:auto;padding:36px 22px;background:#f4f7fb;min-height:100vh}header{background:#10243e;color:#fff;border-radius:22px;padding:30px;display:flex;justify-content:space-between;align-items:center}header span{font-size:12px;letter-spacing:1.4px;opacity:.7}header h1{margin:8px 0}header p{color:#c8d4e3}header a{color:#fff;text-decoration:none;border:1px solid #ffffff40;padding:10px 14px;border-radius:9px}.panel{background:#fff;border:1px solid #e3e9f1;border-radius:16px;padding:22px;overflow:auto}.import-panel{margin-top:18px;display:grid;grid-template-columns:1fr auto;gap:18px;align-items:center}.import-panel h2{margin:0 0 6px}.import-panel p{margin:0;color:#718096}.import-actions{display:flex;gap:10px;align-items:center}.download,.upload{border-radius:9px;padding:10px 14px;text-decoration:none;font-weight:700;cursor:pointer}.download{background:#245eea;color:#fff}.upload{background:#eef3ff;color:#245eea}.upload input{display:none}.result{grid-column:1/-1;background:#f7f9fc;border-radius:10px;padding:12px}.errors{margin-top:8px;color:#b42318;display:grid;gap:4px;font-size:14px}.layout{display:grid;grid-template-columns:.8fr 1.2fr;gap:18px;margin-top:18px}.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}.grid label{display:grid;gap:7px;font-weight:600}.grid label em{color:#d92d20;font-style:normal}.grid input,.grid select{border:1px solid #d8e0eb;border-radius:9px;padding:10px}.role-tip{margin-top:14px;padding:12px 14px;background:#f1f6ff;border:1px solid #d6e4ff;border-radius:10px;color:#48617f;line-height:1.65;font-size:13px}.check{display:flex;gap:8px;margin-top:15px}.actions{display:flex;gap:9px;margin-top:18px}.actions button,td button{border:0;border-radius:8px;padding:9px 13px}.primary{background:#245eea;color:#fff}.error{margin-top:12px;color:#b42318;background:#fff4f2;border:1px solid #fecdca;padding:11px 12px;border-radius:9px;display:grid;gap:3px}.error span{font-size:14px}table{width:100%;border-collapse:collapse;min-width:700px}th,td{text-align:left;padding:11px;border-top:1px solid #edf1f5}th{color:#718096;font-size:13px}@media(max-width:800px){.layout,.grid,.import-panel{grid-template-columns:1fr}.import-actions{align-items:stretch;flex-direction:column}.download,.upload{text-align:center}header{display:block}header a{display:inline-block;margin-top:10px}}

.page{max-width:1480px}.layout{display:block}.list{min-width:0;overflow:visible}.user-toolbar,.user-filters,.user-pagination{display:flex;align-items:center;gap:12px;flex-wrap:wrap}.user-toolbar{justify-content:space-between;margin-bottom:16px}.user-toolbar h2{margin:0}.user-filters{margin-bottom:16px}.user-filters input{flex:1;min-width:180px;border:1px solid #d8e0eb;border-radius:9px;padding:11px}.user-filters select{width:auto;min-width:140px}.user-table-wrap{overflow:auto;border:1px solid #edf1f5;border-radius:10px}table{min-width:1050px}th,td{white-space:nowrap;vertical-align:middle}td:nth-child(4){white-space:normal;min-width:160px;max-width:280px;overflow-wrap:anywhere}th:last-child,td:last-child{position:sticky;right:0;background:#fff;box-shadow:-5px 0 9px #10243e09}th:last-child{background:#fafbfd}tbody tr:hover td{background:#f8faff}.user-role,.user-status{display:inline-block;padding:5px 9px;border-radius:6px;background:#eef2f7;color:#475569;font-size:13px}.user-status.enabled{background:#e8f7ef;color:#16724a}.user-pagination{justify-content:flex-end;margin-top:16px;color:#64748b;font-size:13px}.user-pagination button{border:1px solid #d8e0eb;background:white;border-radius:8px;padding:8px 12px}.user-pagination button:disabled{opacity:.45;cursor:not-allowed}.user-modal{position:fixed;inset:0;background:#10243e80;z-index:1000;display:grid;place-items:center;padding:18px;overflow:auto}.user-dialog{width:min(680px,100%);max-height:calc(100dvh - 36px);overflow:auto}.user-dialog h2{margin-top:0}.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.grid input,.grid select{min-width:0;width:100%}.check{align-items:center;justify-content:flex-start}.check input{width:18px;height:18px;padding:0;margin:0;flex:none}.actions{justify-content:flex-end}@media(max-width:800px){.grid{grid-template-columns:1fr}.page{padding:16px}.panel{padding:16px}.user-pagination{justify-content:flex-start}}
</style>
