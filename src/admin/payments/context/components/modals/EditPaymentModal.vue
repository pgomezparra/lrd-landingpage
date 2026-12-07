<template>
  <VueFinalModal
    modal-id="editPaymentModal"
    :class="['confirm-modal', { darkMode: theme === 'dark' }]"
    content-class="confirm-modal-content"
    overlay-transition="vfm-fade"
    content-transition="vfm-fade"
    :click-to-close="false"
    :esc-to-close="false"
    @beforeOpen="onOpened"
    @closed="onClosed"
  >
    <div>
      <p class="modal-title">Editar pago</p>
      <div class="modal-body">
        <p>Estudiante: <b>{{ studentStore.selectedStudent.getName() }} {{ studentStore.selectedStudent.getSurname()
          }}</b> ({{ studentStore.selectedStudent.getGrade() }})
        </p>
        <div class="container-form-edit">
          <div class="form-group">
            <p>Fecha</p>
            <Datepicker
              v-model="payment.date"
              :autoApply="true"
              :enable-time-picker="false"
              format="yyyy-MM-dd"
              locale="es"
              :maxDate="new Date()"
              :clearable="false"
              :dark="theme === 'dark'"
              teleport
            />
          </div>
          <div class="form-group">
            <p>Tipo de pago</p>
            <CustomSelect
              v-model="payment.payment_type_id"
              :options="paymentTypeOptions"
              :disabled="true"
            />
          </div>
        </div>

        <div class="container-form-edit">
          <div v-if="paymentStore.selectedPayment.isPension()" class="form-group">
            <p>Mes</p>
            <CustomSelect
              v-model="payment.month_id"
              :options="monthOptions"
              placeholder="Mes"
              :disabled="true"
            />
          </div>
          <div v-if="paymentStore.selectedPayment.isPension()" class="form-group switch-group">
            <p>No paga</p>
            <label class="switch">
              <input
                type="checkbox"
                role="switch"
                aria-label="No paga"
                :aria-checked="payment.excluded"
                v-model="payment.excluded"
              />
              <span class="slider"></span>
            </label>
          </div>
        </div>
        <div class="container-form-edit">
          <div class="form-group">
            <p>Método de pago</p>
            <CustomSelect
              v-model="payment.payment_method_id"
              :options="paymentMethodOptions"
              placeholder="Método de pago"
              :disabled="payment.excluded"
            />
          </div>
          <div v-if="payment.payment_method_id === 2" class="form-group">
            <p>Código de transferencia</p>
            <input
              v-model="payment.transfer_code"
              type="text"
              placeholder="Código de transferencia"
              ref="transferCode"
            />
          </div>
        </div>
        <div class="form-group">
          <p>Descripción</p>
          <textarea
            v-model="payment.description"
            placeholder="Descripción"
            rows="2"
            class="textAreaPayment"
            ref="description"
          ></textarea>
        </div>
        <div class="form-group">
          <p>Valor</p>
          <CurrencyInput
            v-model="payment.value"
            :disabled="payment.excluded"
            placeholder="Valor"
          />
        </div>
        <div class="form-group">
          <p>
            Autor: <span>{{ payment.author }}</span>
          </p>
        </div>
      </div>

      <div class="modal-actions">
        <button class="button-standard button-edit" @click="closeModal">Cancelar</button>
        <button class="button-standard button-edit" @click="updatePayment">Actualizar</button>
      </div>
    </div>
  </VueFinalModal>
</template>

<script setup>
import { useVfm, VueFinalModal } from 'vue-final-modal'
import { useStudentStore } from '@/admin/students/context/store/studentStore.js'
import { computed, nextTick, reactive, ref, watch } from 'vue'
import { parse } from '@formkit/tempo'
import { usePaymentStore } from '@/admin/payments/context/store/paymentStore.js'
import { usePreferenceStore } from '@/admin/general/context/store/preferenceStore.js'
import Datepicker from '@vuepic/vue-datepicker'
import CurrencyInput from '@/admin/shared/components/CurrencyInput.vue'
import CustomSelect from '@/admin/shared/components/CustomSelect.vue'
import { notifications } from '@/shared/notifications.js'

const vfm = useVfm()
const studentStore = useStudentStore()
const paymentStore = usePaymentStore()
const preferencesStore = usePreferenceStore()
const theme = computed(() => preferencesStore.theme)

const transferCode = ref(null)
const description = ref(null)

const paymentTypeOptions = [
  { value: 1, label: 'Matrícula' },
  { value: 2, label: 'Pensión' }
]

const paymentMethodOptions = [
  { value: 1, label: 'Efectivo' },
  { value: 2, label: 'Transferencia' }
]

const monthOptions = computed(() =>
  preferencesStore.months.map((month) => ({
    value: month.getId(),
    label: month.getMonth()
  }))
)

const payment = reactive({
  id: 0,
  date: new Date(),
  description: '',
  month_id: 0,
  value: 0,
  payment_type_id: 0,
  excluded: false,
  payment_method_id: 0,
  year: 0,
  student_id: 0,
  transfer_code: '',
  author: ''
})

const emit = defineEmits(['refresh'])

watch(
  () => payment.payment_method_id,
  (newMethodId) => {
    nextTick(() => {
      newMethodId === 2 ? transferCode.value?.focus() : description.value?.focus()
    })
  }
)

const updatePayment = async () => {
  if (!validateData()) return

  if (payment.payment_method_id !== 2) payment.transfer_code = ''

  preferencesStore.setLoading(true)
  try {
    const response = await paymentStore.updatePayment(payment)
    if (response.status === 200) {
      notifications.notify('El pago se ha actualizado correctamente', 'success')
      closeModal()
      emit('refresh')
    } else if (response.status === 409) {
      notifications.notify(response.message, 'error')
    } else {
      notifications.notify('No se pudo actualizar el pago', 'error')
    }
  } catch (error) {
    console.error(`error: ${error}`)
  } finally {
    preferencesStore.setLoading(false)
  }
}

const validateData = () => {
  if (payment.date === '') {
    notifications.notify('Debe ingresar la fecha del pago', 'error')
    return false
  }

  if (payment.description === '') {
    notifications.notify('Debe ingresar la descripción del pago', 'error')
    return false
  }

  if ((payment.value === '0' || payment.value === '' || payment.value === 0) && !payment.excluded) {
    notifications.notify('Debe ingresar el valor del pago', 'error')
    return false
  }

  if (payment.payment_method_id === 2 && payment.transfer_code === '') {
    notifications.notify('Debe ingresar el código de transferencia', 'error')
    return false
  }

  return true
}

const onOpened = () => {
  if (!paymentStore.selectedPayment) return
  payment.id = paymentStore.selectedPayment.getId()
  payment.date = parse(paymentStore.selectedPayment.getDate(), 'YYYY-MM-DD')
  payment.description = paymentStore.selectedPayment.getDescription()
  payment.month_id = paymentStore.selectedPayment.getMonthId()
  payment.value = paymentStore.selectedPayment.getValue()
  payment.payment_type_id = paymentStore.selectedPayment.getPaymentTypeId()
  payment.excluded = paymentStore.selectedPayment.isExcluded()
  payment.payment_method_id = paymentStore.selectedPayment.getPaymentMethodId()
  if (paymentStore.selectedPayment.getTransferCode())
    payment.transfer_code = paymentStore.selectedPayment.getTransferCode()
  payment.year = studentStore.selectedStudent.getYear()
  payment.student_id = studentStore.selectedStudent.getId()
  payment.author = paymentStore.selectedPayment.getAuthor() ?? 'Automático'
}

const onClosed = () => {
  paymentStore.setSelectedPayment(null)
  payment.id = 0
  payment.date = new Date()
  payment.description = ''
  payment.month_id = 0
  payment.value = 0
  payment.payment_type_id = 0
  payment.excluded = false
  payment.payment_method_id = 0
  payment.year = 0
  payment.student_id = 0
  payment.transfer_code = ''
  payment.author = ''
}

const closeModal = () => {
  vfm.close('editPaymentModal')
}
</script>
