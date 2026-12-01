<template>
  <div class="content-wrapper mb-5">
    <section class="content-header">
      <div class="container-fluid"></div>
    </section>

    <section class="content">
      <div class="card card-outline card-info">
        <div class="card-header">
          <h3 class="card-title">
            <i class="nav-icon fas fa-user-tag"></i>
            <b>Map Role IT Portal</b>
          </h3>
          <div class="card-tools"></div>
        </div>
        <div class="card-body">
          <b-alert :show="itPortalError" variant="danger">
            {{ itPortalMessage }}
          </b-alert>
          <b-alert :show="noApplications" variant="warning">
            Belum ada aplikasi di IT Portal.
          </b-alert>

          <b-form-group
            label="Aplikasi"
            label-for="filter-app"
            label-cols-md="1"
            class="mb-3"
          >
            <multiselect
              id="filter-app"
              :value="filterApp"
              :options="applications"
              label="name"
              track-by="id"
              :searchable="true"
              :allow-empty="false"
              :loading="isLoadingApplications"
              :disabled="appsError || noApplications"
              deselect-label=""
              placeholder="Pilih Aplikasi"
              style="max-width: 400px"
              @input="changeApplication"
            ></multiselect>
          </b-form-group>

          <div class="input-group mb-3">
            <div class="input-group-prepend">
              <button
                class="btn btn-info btn-sm"
                style="padding-top: 8px"
                title="Tambah"
                :disabled="itPortalError || !filterApp"
                @click="showModal(false)"
              >
                <i class="fa fa-plus-circle"></i>
              </button>
              <button
                title="Export To Excel"
                class="btn btn-info"
                :disabled="noApplications"
                @click="exportData"
              >
                <i class="fa fa-file-excel"></i>
              </button>
            </div>
            <input
              type="text"
              class="form-control"
              v-model="search"
              :disabled="noApplications"
              @keypress.enter="searchData"
              placeholder="Cari Role IT Portal / Role..."
            />
            <div class="input-group-append">
              <button
                @click="searchData"
                class="btn btn-info"
                :disabled="noApplications"
              >
                <i class="fa fa-search"></i> CARI
              </button>
            </div>
          </div>

          <template v-if="!noApplications">
            <b-table
              small
              responsive
              striped
              bordered
              hover
              :items="posts"
              :fields="fields"
              show-empty
              empty-text="Tidak ada data"
              :busy="loading"
            >
              <template #cell(actions)="data">
                <button
                  class="btn btn-primary btn-sm mr-1"
                  title="Ubah Data"
                  :disabled="itPortalError"
                  @click="showModal(true, data.item)"
                >
                  <i class="fa fa-pencil-alt"></i>
                </button>
                <button
                  class="btn btn-danger btn-sm"
                  title="Hapus Data"
                  @click="deletePost(data.item)"
                >
                  <i class="fa fa-trash"></i>
                </button>
              </template>
              <template #cell(is_active)="data">
                <span
                  class="badge"
                  :class="
                    data.item.is_active === 'Y'
                      ? 'badge-success'
                      : 'badge-secondary'
                  "
                >
                  {{ data.item.is_active === 'Y' ? 'Ya' : 'Tidak' }}
                </span>
              </template>
            </b-table>

            <b-row>
              <b-col>
                <b-pagination
                  v-model="pagination.current_page"
                  :total-rows="pagination.total"
                  :per-page="pagination.per_page"
                  @change="changePage"
                  align="left"
                  class="mt-1"
                ></b-pagination>
              </b-col>
              <b-col class="text-right" align-self="center">
                {{ rowcount }} data
              </b-col>
            </b-row>
          </template>
        </div>
      </div>
    </section>

    <!-- Modal Form Tambah / Ubah -->
    <b-modal
      id="modal-form"
      :title="editMode ? 'Ubah Mapping Role' : 'Tambah Mapping Role'"
      ok-title="Simpan"
      cancel-title="Batal"
      :ok-disabled="saving"
      @ok="submitForm"
    >
      <form @submit.stop.prevent="submitForm">
        <b-form-group
          label="Aplikasi *"
          label-for="form-app"
          :invalid-feedback="
            errors.application_id ? errors.application_id[0] : ''
          "
          :state="errors.application_id ? false : null"
        >
          <multiselect
            id="form-app"
            :value="form.application"
            :options="applications"
            label="name"
            track-by="id"
            :searchable="true"
            placeholder="-- Pilih Aplikasi --"
            @input="changeFormApplication"
          ></multiselect>
        </b-form-group>

        <b-form-group
          label="Role IT Portal *"
          label-for="form-app-role"
          :invalid-feedback="
            errors.application_role_id ? errors.application_role_id[0] : ''
          "
          :state="errors.application_role_id ? false : null"
        >
          <multiselect
            id="form-app-role"
            v-model="form.application_role"
            :options="applicationRoleOptions"
            label="name"
            track-by="id"
            :searchable="true"
            :loading="isLoadingApplicationRoles"
            :disabled="!form.application"
            :placeholder="
              form.application
                ? '-- Pilih Role IT Portal --'
                : '-- Pilih Aplikasi dulu --'
            "
          ></multiselect>
        </b-form-group>

        <b-form-group
          label="Role *"
          label-for="form-role"
          :invalid-feedback="errors.P_ROLE_ID ? errors.P_ROLE_ID[0] : ''"
          :state="errors.P_ROLE_ID ? false : null"
        >
          <multiselect
            id="form-role"
            v-model="form.role"
            :options="roles"
            label="NAME"
            track-by="P_ROLE_ID"
            :searchable="true"
            :loading="isLoadingRoles"
            placeholder="-- Pilih Role --"
          ></multiselect>
        </b-form-group>

        <b-form-group
          label="Aktif? *"
          :invalid-feedback="errors.is_active ? errors.is_active[0] : ''"
          :state="errors.is_active ? false : null"
        >
          <b-form-checkbox
            v-model="form.is_active"
            value="Y"
            unchecked-value="N"
            switch
          >
            {{ form.is_active === 'Y' ? 'Ya' : 'Tidak' }}
          </b-form-checkbox>
        </b-form-group>

        <b-form-group
          label="Keterangan"
          label-for="form-description"
          :invalid-feedback="errors.description ? errors.description[0] : ''"
          :state="errors.description ? false : null"
        >
          <b-form-textarea
            id="form-description"
            v-model="form.description"
            rows="3"
            maxlength="128"
          ></b-form-textarea>
        </b-form-group>

        <b-row v-if="editMode && audit" class="audit-info mx-0 py-2">
          <b-col cols="6">
            <small class="text-muted d-block">Dibuat oleh</small>
            <small class="font-weight-bold">
              {{ audit.created_by || '-' }} ·
              {{ formatDateTime(audit.created_at) }}
            </small>
          </b-col>
          <b-col cols="6">
            <small class="text-muted d-block">Terakhir diubah</small>
            <small class="font-weight-bold">
              {{ audit.updated_by || '-' }} ·
              {{ formatDateTime(audit.updated_at) }}
            </small>
          </b-col>
        </b-row>
      </form>
    </b-modal>
  </div>
</template>

<script>
const sameId = (a, b) =>
  a !== null &&
  a !== undefined &&
  b !== null &&
  b !== undefined &&
  String(a).toLowerCase() === String(b).toLowerCase()

export default {
  layout: 'admin',
  head() {
    return { title: 'Mapping - Map Role IT Portal' }
  },
  data() {
    return {
      // Dropdown Aplikasi (IT Portal)
      applications: [],
      isLoadingApplications: false,
      appsLoaded: false,
      // appsError: dropdown aplikasi gagal dimuat; gridError: grid memakai data lokal
      appsError: false,
      gridError: false,
      itPortalMessage: '',
      filterApp: null,

      // Dropdown Role IT Portal per aplikasi & Role (P_ROLE)
      applicationRolesByApp: {},
      isLoadingApplicationRoles: false,
      roles: [],
      isLoadingRoles: false,

      search: '',
      posts: [],
      loading: false,
      pagination: {
        current_page: 1,
        per_page: 10,
        total: 0,
      },
      rowcount: 0,

      // Modal State
      editMode: false,
      selectedId: null,
      saving: false,
      errors: {},
      audit: null,
      form: {
        application: null,
        application_role: null,
        role: null,
        is_active: 'Y',
        description: '',
      },

      fields: [
        {
          key: 'actions',
          label: 'Actions',
          thClass: 'text-center',
          tdClass: 'text-center text-nowrap',
        },
        { key: 'application_role_name', label: 'Role IT Portal' },
        { key: 'role_name', label: 'Role' },
        {
          key: 'is_active',
          label: 'Aktif?',
          thClass: 'text-center',
          tdClass: 'text-center',
        },
      ],
    }
  },
  computed: {
    itPortalError() {
      return this.appsError || this.gridError
    },
    noApplications() {
      return this.appsLoaded && !this.appsError && !this.applications.length
    },
    applicationRoleOptions() {
      if (!this.form.application) return []
      return this.applicationRolesByApp[this.form.application.id] || []
    },
  },
  watch: {
    '$route.query': {
      handler: 'fetchPosts',
      immediate: false,
    },
  },
  async mounted() {
    this.loadRoles()
    await this.loadApplications()

    if (this.appsError) {
      // IT Portal tidak bisa diakses: grid tetap tampil dari tabel lokal
      this.fetchPosts()
      return
    }
    if (!this.applications.length) return

    // Filter Aplikasi default = aplikasi pertama (urut nama A-Z)
    if (this.findApplication(this.$route.query.application_id)) {
      this.fetchPosts()
    } else {
      this.navigate({ application_id: this.applications[0].id }, true)
    }
  },
  methods: {
    findApplication(id) {
      return this.applications.find((a) => sameId(a.id, id)) || null
    },
    findRole(id) {
      return this.roles.find((r) => String(r.P_ROLE_ID) === String(id)) || null
    },
    formatDateTime(value) {
      if (!value) return '-'
      const m = String(value).match(
        /^(\d{4})-(\d{2})-(\d{2})[ T](\d{2}):(\d{2})/
      )
      return m ? `${m[3]}-${m[2]}-${m[1]} ${m[4]}:${m[5]}` : value
    },
    setItPortalMessage(message) {
      this.itPortalMessage =
        message ||
        'Data IT Portal tidak dapat dimuat. Silakan coba lagi atau hubungi tim IT.'
    },
    async loadApplications() {
      this.isLoadingApplications = true
      try {
        const response = await this.$axios.$get(
          '/api/admin/map_role_it_portal/lov_applications'
        )
        if (response.success === false) {
          this.appsError = true
          this.setItPortalMessage(response.message)
        }
        this.applications = response.data || []
      } catch (error) {
        this.appsError = true
        this.setItPortalMessage()
        this.applications = []
      } finally {
        this.isLoadingApplications = false
        this.appsLoaded = true
      }
    },
    async loadRoles() {
      this.isLoadingRoles = true
      try {
        const response = await this.$axios.$get(
          '/api/admin/map_role_it_portal/lov_roles'
        )
        this.roles = response.data || []
      } catch (error) {
        console.error('Error loading role dropdown', error)
      } finally {
        this.isLoadingRoles = false
      }
    },
    async loadApplicationRoles(applicationId) {
      if (this.applicationRolesByApp[applicationId]) return

      this.isLoadingApplicationRoles = true
      try {
        const response = await this.$axios.$get(
          '/api/admin/map_role_it_portal/lov_application_roles',
          { params: { application_id: applicationId } }
        )
        if (response.success === false) {
          this.errors = {
            ...this.errors,
            application_role_id: [response.message],
          }
          return
        }
        this.$set(
          this.applicationRolesByApp,
          applicationId,
          response.data || []
        )
      } catch (error) {
        this.errors = {
          ...this.errors,
          application_role_id: [
            'Data IT Portal tidak dapat dimuat. Silakan coba lagi atau hubungi tim IT.',
          ],
        }
      } finally {
        this.isLoadingApplicationRoles = false
      }
    },
    // Ganti query URL; jika query sama, muat ulang grid secara langsung
    navigate(query, replace = false) {
      const clean = {}
      Object.keys(query).forEach((key) => {
        const value = query[key]
        if (value !== undefined && value !== null && value !== '') {
          clean[key] = String(value)
        }
      })

      const current = this.$route.query
      const same =
        Object.keys(clean).length === Object.keys(current).length &&
        Object.keys(clean).every((key) => current[key] === clean[key])

      if (same) {
        this.fetchPosts()
        return
      }

      const method = replace ? 'replace' : 'push'
      this.$router[method]({ path: this.$route.path, query: clean }).catch(
        () => {}
      )
    },
    async fetchPosts() {
      const query = this.$route.query
      const page = parseInt(query.page) || 1
      const q = query.q || ''
      this.search = q

      const params = { q: q, page: page }
      if (!this.appsError) {
        const app = this.findApplication(query.application_id)
        if (!app) {
          if (this.applications.length) {
            this.navigate({ application_id: this.applications[0].id }, true)
          }
          return
        }
        this.filterApp = app
        params.application_id = app.id
      }

      this.loading = true
      try {
        const response = await this.$axios.$get(
          '/api/admin/map_role_it_portal',
          {
            params,
          }
        )

        this.gridError = response.success === false
        if (this.gridError) this.setItPortalMessage(response.message)

        this.posts = response.data.data
        this.pagination = {
          current_page: response.data.current_page,
          per_page: response.data.per_page,
          total: response.data.total,
        }
        this.rowcount = response.data.total

        // Halaman terakhir kosong (mis. setelah hapus) -> mundur satu halaman
        if (!this.posts.length && page > 1) {
          this.changePage(page - 1)
        }
      } catch (error) {
        this.posts = []
        this.pagination = { current_page: 1, per_page: 10, total: 0 }
        this.rowcount = 0
      } finally {
        this.loading = false
      }
    },
    changeApplication(app) {
      if (!app) return
      // Ganti aplikasi -> grid dimuat ulang dari halaman 1
      this.navigate({ application_id: app.id, q: this.$route.query.q })
    },
    changePage(page) {
      this.navigate({
        application_id: this.$route.query.application_id,
        q: this.$route.query.q,
        page: page,
      })
    },
    searchData() {
      this.navigate({
        application_id: this.$route.query.application_id,
        q: this.search,
      })
    },
    exportData() {
      const params = { q: this.$route.query.q || '' }
      if (!this.appsError && this.filterApp) {
        params.application_id = this.filterApp.id
      }

      const suffix =
        !this.appsError && this.filterApp
          ? `_${this.filterApp.name.replace(/[^A-Za-z0-9-]+/g, '_')}`
          : ''

      this.$axios({
        url: '/api/admin/map_role_it_portal-export',
        method: 'get',
        params,
        responseType: 'blob',
      })
        .then((response) => {
          const url = window.URL.createObjectURL(new Blob([response.data]))
          const link = document.createElement('a')
          link.href = url
          link.setAttribute('download', `Map_Role_IT_Portal${suffix}.xlsx`)
          document.body.appendChild(link)
          link.click()
          document.body.removeChild(link)
          window.URL.revokeObjectURL(url)
        })
        .catch(() => {
          this.$swal.fire('GAGAL!', 'Gagal mengunduh data.', 'error')
        })
    },
    showModal(isEdit, item = null) {
      if (this.itPortalError) return

      this.editMode = isEdit
      this.errors = {}
      this.saving = false

      if (isEdit) {
        this.selectedId = item.id
        this.audit = {
          created_by: item.created_by,
          created_at: item.created_at,
          updated_by: item.updated_by,
          updated_at: item.updated_at,
        }
        this.form = {
          application: this.findApplication(item.application_id),
          application_role: null,
          role: this.findRole(item.P_ROLE_ID) || {
            P_ROLE_ID: item.P_ROLE_ID,
            NAME: item.role_name,
          },
          is_active: item.is_active === 'Y' ? 'Y' : 'N',
          description: item.description || '',
        }
        this.preselectApplicationRole(item.application_role_id)
      } else {
        this.selectedId = null
        this.audit = null
        // Aplikasi terisi sesuai filter aktif di halaman daftar
        this.form = {
          application: this.filterApp,
          application_role: null,
          role: null,
          is_active: 'Y',
          description: '',
        }
        if (this.filterApp) this.loadApplicationRoles(this.filterApp.id)
      }

      this.$bvModal.show('modal-form')
    },
    async preselectApplicationRole(applicationRoleId) {
      const app = this.form.application
      if (!app) return

      await this.loadApplicationRoles(app.id)

      // Abaikan jika aplikasi di form sudah diganti selama memuat
      if (!this.form.application || this.form.application.id !== app.id) return
      this.form.application_role =
        this.applicationRoleOptions.find((r) =>
          sameId(r.id, applicationRoleId)
        ) || null
    },
    changeFormApplication(app) {
      this.form.application = app
      // Saat Aplikasi diganti, Role IT Portal dikosongkan
      this.form.application_role = null
      if (this.errors.application_role_id) {
        const { application_role_id, ...rest } = this.errors
        this.errors = rest
      }
      if (app) this.loadApplicationRoles(app.id)
    },
    async submitForm(bvModalEvent) {
      if (bvModalEvent && bvModalEvent.preventDefault) {
        bvModalEvent.preventDefault()
      }
      if (this.saving) return

      this.saving = true
      this.errors = {}

      const payload = {
        application_id: this.form.application ? this.form.application.id : null,
        application_role_id: this.form.application_role
          ? this.form.application_role.id
          : null,
        P_ROLE_ID: this.form.role ? this.form.role.P_ROLE_ID : null,
        is_active: this.form.is_active,
        description: this.form.description,
      }

      try {
        const response = this.editMode
          ? await this.$axios.put(
              `/api/admin/map_role_it_portal/${this.selectedId}`,
              payload
            )
          : await this.$axios.post('/api/admin/map_role_it_portal', payload)

        if (response.data && response.data.success === false) {
          this.$swal.fire(
            'GAGAL!',
            response.data.message || 'Data gagal disimpan.',
            'error'
          )
          return
        }

        this.$swal.fire({
          title: 'BERHASIL!',
          text: 'Data berhasil disimpan.',
          icon: 'success',
          showConfirmButton: false,
          timer: 1500,
        })
        this.$bvModal.hide('modal-form')

        // Grid dimuat ulang dan filter Aplikasi diganti ke aplikasi yang disimpan
        const savedAppId = payload.application_id
        if (sameId(savedAppId, this.$route.query.application_id)) {
          this.navigate({ ...this.$route.query })
        } else {
          this.navigate({ application_id: savedAppId })
        }
      } catch (err) {
        if (err.response && err.response.status === 422) {
          this.errors = err.response.data || {}
          const messages = Object.values(this.errors)
            .map((m) => (Array.isArray(m) ? m[0] : m))
            .filter(Boolean)
          this.$swal.fire({
            icon: 'error',
            titleText: 'GAGAL!',
            text: messages.length
              ? messages.join(' ')
              : 'Silakan periksa kembali form Anda.',
          })
        } else {
          this.$swal.fire(
            'GAGAL!',
            (err.response && err.response.data && err.response.data.message) ||
              'Terjadi kesalahan',
            'error'
          )
        }
      } finally {
        this.saving = false
      }
    },
    deletePost(item) {
      const portalRole = item.application_role_name || item.application_role_id
      const role = item.role_name || item.P_ROLE_ID

      this.$swal
        .fire({
          titleText: `Hapus mapping ${portalRole} → ${role}?`,
          icon: 'warning',
          showCancelButton: true,
          confirmButtonColor: '#d33',
          cancelButtonColor: '#3085d6',
          confirmButtonText: 'Hapus',
          cancelButtonText: 'Batal',
        })
        .then((result) => {
          if (!result.isConfirmed) return

          this.$axios
            .delete(`/api/admin/map_role_it_portal/${item.id}`)
            .then((response) => {
              if (response.data && response.data.success === false) {
                this.$swal.fire(
                  'GAGAL!',
                  response.data.message || 'Gagal menghapus data.',
                  'error'
                )
              } else {
                this.$swal.fire({
                  title: 'BERHASIL!',
                  text: 'Data berhasil dihapus.',
                  icon: 'success',
                  showConfirmButton: false,
                  timer: 1500,
                })
              }
              // Grid dimuat ulang dengan filter Aplikasi yang sama
              this.fetchPosts()
            })
            .catch(() => {
              this.$swal.fire('GAGAL!', 'Gagal menghapus data.', 'error')
            })
        })
    },
  },
}
</script>

<style scoped>
.card-info.card-outline {
  border-top: 5px solid #504d8d;
}
.card-title {
  color: #504d8d;
}
.audit-info {
  background: #f4f5f9;
  border-radius: 4px;
}
</style>
