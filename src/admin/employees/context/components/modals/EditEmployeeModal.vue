<template>
  <VueFinalModal
    modal-id="editEmployeeModal"
    :class="['confirm-modal', { darkMode: theme === 'dark' }]"
    content-class="confirm-modal-content"
    overlay-transition="vfm-fade"
    content-transition="vfm-fade"
    :click-to-close="false"
    :esc-to-close="false"
    @beforeOpen="beforeOpen"
  >
    <div>
      <p class="modal-title">Editar empleado</p>
      <div class="modal-body">
        <div class="container-form-edit">
          <div class="form-group">
            <p>Tipo de documento</p>
            <CustomSelect
              v-model="employee.documentType"
              :options="documentTypeOptions"
              label-key="label"
              value-key="value"
              placeholder="Seleccione un tipo de documento"
            />
          </div>
          <div class="form-group">
            <p>Documento</p>
            <input v-model="employee.document" type="text" placeholder="Documento" maxlength="20" />
          </div>
        </div>
        <div class="form-group">
          <p>Nombres</p>
          <input v-model="employee.name" type="text" placeholder="Nombre" maxlength="30" />
        </div>
        <div class="form-group">
          <p>Apellidos</p>
          <input v-model="employee.surname" type="text" placeholder="Apellido" maxlength="30" />
        </div>
        <div class="form-group">
          <p>Salario</p>
          <CurrencyInput v-model="employee.salary" placeholder="Salario" />
        </div>
        <div class="form-group">
          <p>Fecha de ingreso</p>
          <Datepicker
            v-model="employee.admissionDate"
            :autoApply="true"
            :enable-time-picker="false"
            :format="'yyyy-MM-dd'"
            locale="es"
            :maxDate="new Date()"
            :clearable="false"
            :dark="theme === 'dark'"
            teleport
          />
        </div>
        <div class="form-group">
          <p>Fecha de salida</p>
          <Datepicker
            v-model="employee.departureDate"
            :autoApply="true"
            :enable-time-picker="false"
            :format="'yyyy-MM-dd'"
            locale="es"
            :clearable="false"
            :dark="theme === 'dark'"
            teleport
            placeholder="Seleccionar fecha de salida"
          />
        </div>
        <div class="container-form-edit">
          <div class="form-group">
            <p>Tipo de empleado</p>
            <CustomSelect
              v-model="employee.type"
              :options="employeeTypeOptions"
              label-key="label"
              value-key="value"
              placeholder="Seleccione un tipo de empleado"
            />
          </div>
          <div class="form-group">
            <p>Estado</p>
            <CustomSelect
              v-model="employee.active"
              :options="statusOptions"
              label-key="label"
              value-key="value"
              placeholder="Seleccione un estado"
            />
          </div>
        </div>
      </div>

      <div class="modal-actions">
        <button class="button-standard button-edit" @click="closeModal">Cancelar</button>
        <button class="button-standard button-edit" @click="updateEmployee">Actualizar</button>
      </div>
    </div>
  </VueFinalModal>
</template>

<script setup>
import { useVfm, VueFinalModal } from 'vue-final-modal'
import { computed, reactive } from 'vue'
import { usePreferenceStore } from '@/admin/general/context/store/preferenceStore.js'
import { notifications } from '@/shared/notifications.js'
import { DOCUMENT_TYPES_TEXT, EMPLOYEE_TYPES } from '@/admin/shared/constants.js'
import { useEmployeeStore } from '@/admin/employees/context/store/employeeStore.js'
import Datepicker from '@vuepic/vue-datepicker'
import CustomSelect from '@/admin/shared/components/CustomSelect.vue'
import CurrencyInput from '@/admin/shared/components/CurrencyInput.vue'

const vfm = useVfm()
const employeeStore = useEmployeeStore()
const preferenceStore = usePreferenceStore()
const theme = computed(() => preferenceStore.theme)
const emit = defineEmits(['changeActive', 'refresh'])

const documentTypeOptions = computed(() =>
  Object.entries(DOCUMENT_TYPES_TEXT).map(([value, label]) => ({ label, value }))
)

const employeeTypeOptions = computed(() =>
  Object.entries(EMPLOYEE_TYPES).map(([value, label]) => ({ label, value }))
)

const statusOptions = [
  { label: 'Activo', value: true },
  { label: 'Inactivo', value: false }
]

const employee = reactive({
  id: '',
  documentType: '',
  document: '',
  name: '',
  surname: '',
  salary: 0,
  type: '',
  active: false,
  year: preferenceStore.selectedYear,
  admissionDate: new Date(),
  departureDate: null
})

const beforeOpen = () => {
  clearInputs()
  if (!employeeStore.selectedEmployee) return
  employee.id = employeeStore.selectedEmployee.getId()
  employee.documentType = employeeStore.selectedEmployee.getDocumentType()
  employee.document = employeeStore.selectedEmployee.getDocumentNumber()
  employee.name = employeeStore.selectedEmployee.getName()
  employee.surname = employeeStore.selectedEmployee.getSurname()
  employee.salary = employeeStore.selectedEmployee.getSalary()
  employee.type = employeeStore.selectedEmployee.getEmployeeType()
  employee.active = employeeStore.selectedEmployee.isActive()
  employee.year = employeeStore.selectedEmployee.getYear()
  employee.admissionDate = employeeStore.selectedEmployee.getAdmissionDate() ? new Date(employeeStore.selectedEmployee.getAdmissionDate() * 1000) : new Date()
  employee.departureDate = employeeStore.selectedEmployee.getDepartureDate() ? new Date(employeeStore.selectedEmployee.getDepartureDate() * 1000) : null
}

const updateEmployee = async () => {
  if (!validateData()) return

  preferenceStore.setLoading(true)
  try {
    const response = await employeeStore.updateEmployee(employee)
    if (response.status === 200) {
      notifications.notify('El empleado se ha actualizado correctamente', 'success')
      closeModal()
      if (employeeStore.selectedEmployee.isActive() !== employee.active) {
        emit('changeActive')
      } else {
        emit('refresh')
      }
    } else {
      notifications.notify('No se pudo actualizar el empleado', 'error')
    }
  } catch (error) {
    console.error(`error: ${error}`)
  } finally {
    preferenceStore.setLoading(false)
  }
}

const validateData = () => {
  if (employee.documentType === '') {
    notifications.notify('Debe seleccionar el tipo de documento del empleado', 'error')
    return false
  }

  if (employee.document === '') {
    notifications.notify('El documento del empleado no puede estar vacío', 'error')
    return false
  }

  if (employee.name === '') {
    notifications.notify('El nombre del empleado no puede estar vacío', 'error')
    return false
  }

  if (employee.surname === '') {
    notifications.notify('El apellido del empleado no puede estar vacío', 'error')
    return false
  }

  if (employee.type === '') {
    notifications.notify('Debe seleccionar el tipo de empleado', 'error')
    return false
  }

  if (!employee.admissionDate) {
    notifications.notify('Debe seleccionar la fecha de ingreso', 'error')
    return false
  }

  return true
}

const clearInputs = () => {
  employee.id = ''
  employee.name = ''
  employee.surname = ''
  employee.documentType = ''
  employee.document = ''
  employee.salary = 0
  employee.type = ''
  employee.active = false
  employee.year = preferenceStore.selectedYear
  employee.admissionDate = new Date()
  employee.departureDate = null
}

const closeModal = () => {
  vfm.close('editEmployeeModal')
}
</script>
