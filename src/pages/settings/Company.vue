<template>
  <div class="d-flex flex-column gap-4">
    <!-- Header -->
    <div class="page-header">
      <div>
        <h2 class="page-header-title">
          <i class="bi bi-buildings-fill"></i>
          Company Settings
        </h2>
        <p class="page-header-sub">Configure your corporate identity and business profile</p>
      </div>
    </div>

    <!-- Skeleton Loading -->
    <div v-if="loading" class="card p-4">
      <div class="skeleton mb-4" style="height: 20px; width: 140px;"></div>
      <div v-for="i in 3" :key="i" class="mb-3">
        <div class="skeleton mb-2" style="height: 12px; width: 100px;"></div>
        <div class="skeleton" style="height: 38px; width: 100%; border-radius: 8px;"></div>
      </div>
    </div>

    <form v-else @submit.prevent="updateCompany">
      <div class="row g-4">
        <!-- LEFT: Business Profile -->
        <div class="col-12 col-lg-8 d-flex flex-column gap-4">
          <!-- Card 1: Business Profile -->
          <div class="card">
            <div class="card-header">
              <i class="bi bi-building"></i>
              Business Profile
            </div>
            <div class="card-body">
              <div class="mb-3">
                <label class="form-label" for="company-name">Business Name *</label>
                <input
                  id="company-name"
                  v-model="form.name"
                  type="text"
                  :class="['form-control', { 'is-invalid': validationErrors.name }]"
                  @input="clearError('name')"
                  required
                />
                <div v-if="validationErrors.name" class="invalid-feedback">{{ validationErrors.name[0] }}</div>
              </div>

              <div class="mb-3">
                <label class="form-label" for="company-email">Email Address *</label>
                <input
                  id="company-email"
                  v-model="form.email"
                  type="email"
                  :class="['form-control', { 'is-invalid': validationErrors.email }]"
                  @input="clearError('email')"
                  required
                />
                <div v-if="validationErrors.email" class="invalid-feedback">{{ validationErrors.email[0] }}</div>
              </div>

              <div class="mb-3">
                <label class="form-label" for="company-phone">Primary Contact Phone</label>
                <input
                  id="company-phone"
                  v-model="form.phone"
                  type="text"
                  :class="['form-control', { 'is-invalid': validationErrors.phone }]"
                  placeholder="e.g. +91 98765 43210"
                  @input="clearError('phone')"
                />
                <div v-if="validationErrors.phone" class="invalid-feedback">{{ validationErrors.phone[0] }}</div>
              </div>

              <div class="row g-3 mb-0">
                <div class="col-6">
                  <label class="form-label" for="company-country">Country Code</label>
                  <input id="company-country" v-model="form.country" type="text" class="form-control" readonly />
                </div>
                <div class="col-6">
                  <label class="form-label" for="company-timezone">Default Timezone</label>
                  <input id="company-timezone" v-model="form.timezone" type="text" class="form-control" readonly />
                </div>
              </div>
            </div>
            <div class="card-footer d-flex justify-content-end">
              <button type="submit" class="btn btn-primary" :disabled="saving" id="save-company-btn">
                <span v-if="saving" class="spinner-border spinner-border-sm me-2" role="status"></span>
                <span v-if="saving">Saving...</span>
                <span v-else>
                  <i class="bi bi-floppy"></i> Save Settings
                </span>
              </button>
            </div>
          </div>
        </div>

        <!-- RIGHT: Deployment Info -->
        <div class="col-12 col-lg-4 d-flex flex-column gap-4">
          <!-- Deployment Info -->
          <div class="card">
            <div class="card-header">
              <i class="bi bi-info-circle-fill"></i>
              Deployment Region &amp; Locale
            </div>
            <div class="card-body d-flex flex-column gap-3" style="font-size:0.875rem;">
              <div>
                <span class="info-label">Region</span>
                <p style="color:var(--text-primary);margin:0;font-weight:500;">India (IN)</p>
              </div>
              <div>
                <span class="info-label">Timezone</span>
                <p style="color:var(--text-primary);margin:0;font-weight:500;">Asia/Kolkata (IST +05:30)</p>
              </div>
              <div>
                <span class="info-label">Currency</span>
                <p style="color:var(--text-primary);margin:0;font-weight:500;">Indian Rupee (₹ INR)</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue';
import { useToast } from '@/composables/useToast';
import api from '@/api/axios';

const toast = useToast();

const loading = ref(true);
const saving = ref(false);
const validationErrors = ref({});

const clearError = (field) => {
  if (validationErrors.value[field]) {
    delete validationErrors.value[field];
  }
};

const form = reactive({
  name: '',
  email: '',
  phone: '',
  country: 'IN',
  timezone: 'Asia/Kolkata',
});

const loadCompany = async () => {
  try {
    const response = await api.get('/company');
    const company = response.data.company;

    if (company) {
      form.name = company.name || '';
      form.email = company.email || '';
      form.phone = company.phone || '';
      form.country = company.country || 'IN';
      form.timezone = company.timezone || 'Asia/Kolkata';
    }
  } catch (err) {
    toast.error('Failed to load company profile.');
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  loadCompany();
});

const updateCompany = async () => {
  saving.value = true;
  validationErrors.value = {};
  try {
    const payload = {
      name: form.name,
      email: form.email,
      phone: form.phone,
    };

    await api.put('/company', payload);
    toast.success('Company settings saved successfully.');
  } catch (err) {
    if (err.response?.data?.errors) {
      validationErrors.value = err.response.data.errors;
      const firstMsg = Object.values(err.response.data.errors).flat()[0];
      toast.error(firstMsg || 'Failed to save company settings.');
    } else {
      toast.error(err.response?.data?.message || err.message || 'Failed to save company settings.');
    }
  } finally {
    saving.value = false;
  }
};
</script>
