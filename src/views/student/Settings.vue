<script setup>
import { ref, onMounted, computed, watch } from "vue";
import { toast } from "vue3-toastify";
import StudentSidebar from "@/common/student/sidebar.vue";
import { studentService } from "@/services/student/studentService";

// --- CKEDITOR 4 ---
import CKEditor from "@mayasabha/ckeditor4-vue3";
const Ckeditor = CKEditor.component;

// --- CONFIG ---
const API_BASE_URL = import.meta.env.VITE_IMAGE_URL;

// Config cho CKEditor (Tối ưu cho CV)
const editorConfig = {
  toolbar: [
    ["Format", "Font", "FontSize"],
    ["Bold", "Italic", "Underline", "RemoveFormat"],
    ["TextColor", "BGColor"],
    ["NumberedList", "BulletedList"],
    ["JustifyLeft", "JustifyCenter", "JustifyRight", "JustifyBlock"],
    ["Maximize"],
  ],
  height: 150, // Chiều cao vừa phải cho các ô thông tin
  language: "vi",
  resize_enabled: false,
  removePlugins: "elementspath", // Ẩn thanh path dưới cùng cho gọn
};

// --- STATE ---
const isSidebarOpen = ref(false);
const toggleSidebar = () => (isSidebarOpen.value = !isSidebarOpen.value);

const isLoading = ref(false);
const isSaving = ref(false);
const isTogglingOpenToWork = ref(false);
const studentProfile = ref(null);
const isEditMode = ref(false);
const updateMethod = ref("manual"); // 'manual' | 'pdf'

// Errors Object
const errors = ref({});

// --- FILE REF ---
const fileInputRef = ref(null);

// File State
const avatarFile = ref(null);
const avatarPreview = ref(null);
const resumeFile = ref(null);
const resumeFileName = ref("");

// Form Data
const formData = ref({
  name: "",
  gpa: null,
  skills: "",
  major: "",
  yearOfStudy: null,
  languages: "",
  certifications: "",
  experiences: "",
  projects: "",
  educations: "",
  archievements: "",
  openToWork: false,
});

// Computed
const hasProfile = computed(() => studentProfile.value !== null);

const displayAvatar = computed(() => {
  if (avatarPreview.value) return avatarPreview.value;
  if (studentProfile.value?.avatarUrl) {
    return `${API_BASE_URL}${studentProfile.value.avatarUrl}`;
  }
  return `https://ui-avatars.com/api/?name=${
    formData.value.name || "User"
  }&background=0D8ABC&color=fff&size=128&font-size=0.4`;
});

// --- VALIDATION LOGIC ---
const validateForm = () => {
  errors.value = {}; // Reset errors
  let isValid = true;

  if (updateMethod.value === "pdf") {
    if (!resumeFile.value) {
      toast.error("Vui lòng chọn file PDF!");
      return false;
    }
    return true;
  }

  // 1. Họ và tên
  if (!formData.value.name?.trim()) {
    errors.value.name = "Họ và tên là bắt buộc.";
    isValid = false;
  }

  // 2. Chuyên ngành
  if (!formData.value.major?.trim()) {
    errors.value.major = "Chuyên ngành là bắt buộc.";
    isValid = false;
  }

  // 3. GPA (Float, 0 < GPA <= 4)
  if (formData.value.gpa === null || formData.value.gpa === "") {
    errors.value.gpa = "GPA là bắt buộc.";
    isValid = false;
  } else {
    const gpa = parseFloat(formData.value.gpa);
    if (isNaN(gpa) || gpa <= 0 || gpa > 4) {
      errors.value.gpa = "GPA phải lớn hơn 0 và nhỏ hơn hoặc bằng 4.";
      isValid = false;
    }
  }

  // 4. Năm học (Int, 1 <= Year <= 6)
  if (!formData.value.yearOfStudy) {
    errors.value.yearOfStudy = "Năm học là bắt buộc.";
    isValid = false;
  } else {
    const year = parseInt(formData.value.yearOfStudy);
    if (isNaN(year) || year < 1 || year > 6) {
      errors.value.yearOfStudy = "Năm học phải từ 1 đến 6.";
      isValid = false;
    }
  }

  // 5. Các trường text bắt buộc (Check CKEditor content)
  // Lưu ý: CKEditor trống đôi khi trả về chuỗi rỗng hoặc <p>&nbsp;</p>
  const checkEditorContent = (content) => {
    if (!content) return false;
    const cleanContent = content.replace(/<[^>]*>?/gm, "").trim(); // Strip HTML tags
    return cleanContent.length > 0;
  };

  const requiredTextFields = [
    { field: "educations", label: "Học vấn" },
    { field: "skills", label: "Kỹ năng" },
    { field: "experiences", label: "Kinh nghiệm" },
    { field: "projects", label: "Dự án" },
  ];

  requiredTextFields.forEach(({ field, label }) => {
    if (!checkEditorContent(formData.value[field])) {
      errors.value[field] = `${label} là thông tin bắt buộc.`;
      isValid = false;
    }
  });

  if (!isValid) {
    toast.error("Vui lòng kiểm tra lại các trường thông tin báo đỏ.");
  }

  return isValid;
};

// Clear error when user types (Deep watch for object changes)
watch(
  formData,
  (newVal) => {
    Object.keys(newVal).forEach((key) => {
      // Logic đơn giản để xóa lỗi khi người dùng bắt đầu nhập
      if (errors.value[key] && newVal[key]) {
        delete errors.value[key];
      }
    });
  },
  { deep: true }
);

// --- HANDLERS ---
const handleResumeUpload = (event) => {
  const file = event.target.files[0];
  if (!file) return;
  if (file.type !== "application/pdf") {
    toast.error("Chỉ chấp nhận file PDF!");
    event.target.value = "";
    return;
  }
  if (file.size > 5 * 1024 * 1024) {
    toast.error("File quá lớn (Max 5MB)!");
    event.target.value = "";
    return;
  }
  resumeFile.value = file;
  resumeFileName.value = file.name;
};

const handleAvatarUpload = (event) => {
  const file = event.target.files[0];
  if (!file) return;
  if (!file.type.startsWith("image/")) {
    toast.error("Vui lòng chọn ảnh!");
    return;
  }
  if (file.size > 2 * 1024 * 1024) {
    toast.error("Ảnh quá lớn (Max 2MB)!");
    return;
  }
  avatarFile.value = file;
  avatarPreview.value = URL.createObjectURL(file);
};

// --- LOGIC UI ---
const toggleEditMode = () => {
  if (!isEditMode.value && studentProfile.value) {
    // Populate Data
    formData.value = { ...studentProfile.value };
    // Reset Files
    avatarFile.value = null;
    if (avatarPreview.value) URL.revokeObjectURL(avatarPreview.value);
    avatarPreview.value = null;
    errors.value = {};
  }
  isEditMode.value = !isEditMode.value;
  updateMethod.value = "manual";
  resumeFile.value = null;
  resumeFileName.value = "";
};

const cancelEdit = () => {
  isEditMode.value = false;
  updateMethod.value = "manual";
  errors.value = {};
  // Reset Files
  resumeFile.value = null;
  resumeFileName.value = "";
  avatarFile.value = null;
  if (avatarPreview.value) URL.revokeObjectURL(avatarPreview.value);
  avatarPreview.value = null;

  // Revert Data
  if (studentProfile.value) {
    formData.value = { ...studentProfile.value };
  }
};

// --- API ACTIONS ---
const buildSubmitFormData = (isPdfMode, overrideOpenToWork = null) => {
  const submitFormData = new FormData();
  const openToWorkValue =
    overrideOpenToWork !== null
      ? overrideOpenToWork
      : formData.value.openToWork;

  if (isPdfMode) {
    if (resumeFile.value) submitFormData.append("ResumeFile", resumeFile.value);
    submitFormData.append(
      "Name",
      formData.value.name || studentProfile.value?.name || ""
    );
  } else {
    // Manual Append
    const fields = [
      "name",
      "gpa",
      "skills",
      "major",
      "yearOfStudy",
      "languages",
      "certifications",
      "experiences",
      "projects",
      "educations",
      "archievements",
    ];
    fields.forEach((field) => {
      if (
        formData.value[field] !== null &&
        formData.value[field] !== undefined
      ) {
        const key = field.charAt(0).toUpperCase() + field.slice(1);
        submitFormData.append(key, formData.value[field]);
      }
    });
  }

  if (avatarFile.value) submitFormData.append("AvatarFile", avatarFile.value);
  submitFormData.append("OpenToWork", openToWorkValue);

  return submitFormData;
};

const saveProfile = async () => {
  if (!validateForm()) return;

  try {
    isSaving.value = true;
    const data = buildSubmitFormData(updateMethod.value === "pdf");
    const response = await studentService.createOrUpdateStudentInfo(data);

    studentProfile.value = response;
    formData.value.openToWork = response.openToWork;

    toast.success(
      hasProfile.value ? "Cập nhật thành công!" : "Tạo hồ sơ thành công!"
    );
    isEditMode.value = false;

    if (avatarPreview.value) URL.revokeObjectURL(avatarPreview.value);
    avatarPreview.value = null;
    avatarFile.value = null;

    await fetchProfile();
  } catch (error) {
    console.error(error);
    toast.error(error.response?.data?.Message || "Lỗi khi lưu hồ sơ.");
  } finally {
    isSaving.value = false;
  }
};

const handleQuickToggleOpenToWork = async (newValue) => {
  if (!hasProfile.value) return;
  try {
    isTogglingOpenToWork.value = true;
    const data = buildSubmitFormData(false, newValue);

    if (studentProfile.value) {
      Object.keys(formData.value).forEach((k) => {
        if (studentProfile.value[k] !== undefined)
          formData.value[k] = studentProfile.value[k];
      });
    }

    const response = await studentService.createOrUpdateStudentInfo(data);
    studentProfile.value = response;
    formData.value.openToWork = response.openToWork;
    toast.success(`Đã ${newValue ? "bật" : "tắt"} Open to Work!`);
  } catch (error) {
    console.error(error);
    toast.error("Không thể thay đổi trạng thái.");
    formData.value.openToWork = !newValue;
  } finally {
    isTogglingOpenToWork.value = false;
  }
};

const fetchProfile = async () => {
  try {
    isLoading.value = true;
    const profile = await studentService.getMyProfile();
    studentProfile.value = profile;
    if (profile) {
      formData.value = { ...profile };
    }
  } catch (error) {
    if (error.response?.status !== 404) {
      toast.error("Lỗi tải thông tin.");
    } else {
      studentProfile.value = null;
    }
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => fetchProfile());
</script>

<template>
  <div class="flex h-screen bg-[#F1F5F9] font-sans text-slate-800">
    <StudentSidebar
      :is-open="isSidebarOpen"
      @close-sidebar="isSidebarOpen = false"
    />

    <div class="flex-1 flex flex-col overflow-hidden relative">
      <header
        class="bg-white/95 backdrop-blur-md border-b border-gray-200 sticky top-0 z-30 shadow-sm"
      >
        <div class="flex items-center justify-between px-4 md:px-8 py-3">
          <div class="flex items-center gap-3">
            <button
              @click="toggleSidebar"
              class="md:hidden text-gray-500 p-2 hover:bg-gray-100 rounded-lg transition-colors"
            >
              <svg
                class="w-6 h-6"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M4 6h16M4 12h16M4 18h16"
                />
              </svg>
            </button>
            <h2
              class="text-lg md:text-xl font-bold bg-gradient-to-r from-blue-700 to-indigo-600 bg-clip-text text-transparent"
            >
              HỒ SƠ CÁ NHÂN
            </h2>
          </div>

          <div v-if="hasProfile && !isEditMode">
            <button
              @click="toggleEditMode"
              class="flex items-center gap-2 bg-white text-blue-600 border border-blue-200 hover:bg-blue-50 px-5 py-2 rounded-full text-sm font-semibold transition-all shadow-sm hover:shadow-md active:scale-95"
            >
              <svg
                class="w-4 h-4"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z"
                />
              </svg>
              <span>Chỉnh sửa</span>
            </button>
          </div>

          <div v-else-if="isEditMode" class="flex gap-3">
            <button
              @click="cancelEdit"
              :disabled="isSaving"
              class="px-5 py-2 text-sm font-semibold text-gray-600 bg-white border border-gray-300 hover:bg-gray-50 rounded-full transition-colors disabled:opacity-50"
            >
              Hủy
            </button>
            <button
              @click="saveProfile"
              :disabled="isSaving"
              class="flex items-center gap-2 bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-700 hover:to-indigo-700 text-white px-6 py-2 rounded-full text-sm font-bold shadow-md hover:shadow-lg active:scale-95 transition-all disabled:opacity-70 disabled:cursor-not-allowed"
            >
              <span
                v-if="isSaving"
                class="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin"
              ></span>
              {{ isSaving ? "Lưu lại..." : "Lưu hồ sơ" }}
            </button>
          </div>
        </div>
      </header>

      <main
        class="flex-1 overflow-x-hidden overflow-y-auto bg-[#F1F5F9] p-4 md:p-6 lg:p-8"
      >
        <div
          v-if="isLoading"
          class="flex flex-col justify-center items-center py-20 h-full"
        >
          <div
            class="animate-spin rounded-full h-12 w-12 border-4 border-blue-600 border-t-transparent mb-4"
          ></div>
          <p class="text-gray-500 font-medium animate-pulse">
            Đang tải dữ liệu...
          </p>
        </div>

        <div
          v-else-if="!hasProfile && !isEditMode"
          class="flex items-center justify-center min-h-[60vh]"
        >
          <div
            class="bg-white rounded-3xl p-10 border border-gray-200 shadow-xl max-w-lg text-center"
          >
            <div
              class="w-24 h-24 bg-blue-50 rounded-full flex items-center justify-center mx-auto mb-6"
            >
              <svg
                class="w-10 h-10 text-blue-600"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold text-gray-900 mb-3">
              Bạn chưa có hồ sơ
            </h3>
            <p class="text-gray-500 mb-8 leading-relaxed">
              Hãy tạo hồ sơ chuyên nghiệp ngay để nhà tuyển dụng có thể tìm thấy
              bạn.
            </p>
            <button
              @click="isEditMode = true"
              class="w-full bg-blue-600 hover:bg-blue-700 text-white px-6 py-3.5 rounded-xl font-bold transition-all shadow-lg shadow-blue-600/30"
            >
              Bắt đầu ngay
            </button>
          </div>
        </div>

        <div v-else class="max-w-7xl mx-auto">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <div class="lg:col-span-4 space-y-6">
              <div
                class="bg-white rounded-2xl shadow-sm border border-gray-200 flex flex-col items-center text-center relative overflow-hidden pb-6"
              >
                <div
                  class="absolute top-0 left-0 w-full h-28 bg-gradient-to-r from-blue-600 via-indigo-600 to-purple-600"
                ></div>

                <div class="relative mt-12 mb-3 group">
                  <div
                    class="p-1.5 bg-white rounded-full shadow-lg inline-block"
                  >
                    <img
                      :src="displayAvatar"
                      class="w-32 h-32 md:w-36 md:h-36 rounded-full object-cover border-4 border-gray-50 bg-gray-100"
                      alt="Avatar"
                    />
                  </div>

                  <div
                    v-if="isEditMode"
                    @click="fileInputRef.click()"
                    class="absolute bottom-2 right-2 bg-white text-gray-700 p-2 rounded-full border border-gray-200 shadow-md cursor-pointer hover:bg-blue-50 hover:text-blue-600 transition-colors z-10"
                    title="Đổi ảnh đại diện"
                  >
                    <svg
                      class="w-5 h-5"
                      fill="none"
                      stroke="currentColor"
                      viewBox="0 0 24 24"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"
                      />
                    </svg>
                  </div>
                  <input
                    ref="fileInputRef"
                    type="file"
                    class="hidden"
                    accept="image/*"
                    @change="handleAvatarUpload"
                  />
                </div>

                <div class="px-6 w-full">
                  <h2 class="text-2xl font-bold text-gray-900 mb-1 break-words">
                    {{
                      isEditMode
                        ? formData.name || "Tên của bạn"
                        : studentProfile.name
                    }}
                  </h2>
                  <p class="text-blue-600 font-medium mb-4 break-words text-lg">
                    {{
                      isEditMode
                        ? formData.major || "Chuyên ngành"
                        : studentProfile.major || "Chưa cập nhật chuyên ngành"
                    }}
                  </p>

                  <div
                    class="w-full bg-blue-50/60 rounded-xl p-4 border border-blue-100 mt-2"
                  >
                    <div class="flex items-center justify-between">
                      <span
                        class="text-sm font-bold text-gray-800 flex items-center gap-1"
                      >
                        <span class="relative flex h-3 w-3 mr-1">
                          <span
                            class="animate-ping absolute inline-flex h-full w-full rounded-full bg-green-400 opacity-75"
                            v-if="formData.openToWork"
                          ></span>
                          <span
                            class="relative inline-flex rounded-full h-3 w-3"
                            :class="
                              formData.openToWork
                                ? 'bg-green-500'
                                : 'bg-gray-400'
                            "
                          ></span>
                        </span>
                        Open to Work
                      </span>
                      <button
                        @click="
                          isEditMode
                            ? (formData.openToWork = !formData.openToWork)
                            : handleQuickToggleOpenToWork(!formData.openToWork)
                        "
                        :disabled="isTogglingOpenToWork"
                        class="relative inline-flex h-6 w-11 items-center rounded-full transition-colors focus:outline-none"
                        :class="
                          (
                            isEditMode
                              ? formData.openToWork
                              : studentProfile?.openToWork
                          )
                            ? 'bg-green-500'
                            : 'bg-gray-300'
                        "
                      >
                        <span
                          class="inline-block h-4 w-4 transform rounded-full bg-white transition-transform duration-200 ease-in-out shadow-sm translate-x-1"
                          :class="
                            (
                              isEditMode
                                ? formData.openToWork
                                : studentProfile?.openToWork
                            )
                              ? 'translate-x-6'
                              : 'translate-x-1'
                          "
                        />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <div
                v-if="!isEditMode"
                class="bg-white rounded-2xl p-6 shadow-sm border border-gray-200"
              >
                <h3
                  class="text-sm font-bold text-gray-500 uppercase tracking-wider mb-4"
                >
                  Thông tin học tập
                </h3>
                <div class="space-y-4">
                  <div
                    class="flex justify-between items-center border-b border-gray-50 pb-2"
                  >
                    <span class="text-gray-600">Năm học</span>
                    <span class="font-bold text-gray-800"
                      >Năm {{ studentProfile.yearOfStudy }}</span
                    >
                  </div>
                  <div
                    class="flex justify-between items-center border-b border-gray-50 pb-2"
                  >
                    <span class="text-gray-600">GPA</span>
                    <span
                      class="inline-flex items-center px-2.5 py-0.5 rounded-md text-sm font-bold bg-yellow-100 text-yellow-800"
                    >
                      {{ studentProfile.gpa }} / 4.0
                    </span>
                  </div>
                </div>
              </div>

              <div
                v-if="!isEditMode"
                class="bg-white rounded-2xl p-6 shadow-sm border border-gray-200"
              >
                <div v-if="studentProfile.resumeUrl">
                  <a
                    :href="`${API_BASE_URL}${studentProfile.resumeUrl}`"
                    target="_blank"
                    class="flex items-center p-3 bg-red-50 border border-red-100 rounded-xl hover:bg-red-100 transition-all group"
                  >
                    <div
                      class="p-2 bg-white rounded-lg shadow-sm mr-3 text-red-500"
                    >
                      <svg
                        class="w-6 h-6"
                        fill="currentColor"
                        viewBox="0 0 24 24"
                      >
                        <path
                          d="M14 2H6c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z"
                        />
                      </svg>
                    </div>
                    <div class="overflow-hidden">
                      <p
                        class="font-bold text-gray-900 group-hover:text-red-700 transition-colors text-sm"
                      >
                        Xem CV Đính kèm
                      </p>
                      <p class="text-xs text-gray-500 mt-0.5">Định dạng PDF</p>
                    </div>
                  </a>
                </div>
                <div v-else class="text-center py-2">
                  <p class="text-gray-400 text-sm italic">Chưa tải lên CV.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-8 space-y-6">
              <template v-if="!isEditMode">
                <div
                  class="bg-white rounded-2xl p-6 md:p-8 shadow-sm border border-gray-200"
                >
                  <div
                    class="flex items-center gap-3 mb-4 border-b border-gray-100 pb-3"
                  >
                    <h3 class="text-xl font-bold text-gray-800">
                      Năng lực & Ngôn ngữ
                    </h3>
                  </div>
                  <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                    <div>
                      <h4
                        class="font-bold text-gray-700 mb-2 flex items-center gap-2"
                      >
                        <span class="w-2 h-2 bg-blue-500 rounded-full"></span>
                        Kỹ năng
                      </h4>
                      <div
                        class="prose prose-sm text-gray-600 ck-content"
                        v-if="studentProfile.skills"
                        v-html="studentProfile.skills"
                      ></div>
                      <p v-else class="text-gray-400 italic text-sm">
                        Chưa cập nhật.
                      </p>
                    </div>
                    <div>
                      <h4
                        class="font-bold text-gray-700 mb-2 flex items-center gap-2"
                      >
                        <span class="w-2 h-2 bg-purple-500 rounded-full"></span>
                        Ngôn ngữ
                      </h4>
                      <div
                        class="prose prose-sm text-gray-600 ck-content"
                        v-if="studentProfile.languages"
                        v-html="studentProfile.languages"
                      ></div>
                      <p v-else class="text-gray-400 italic text-sm">
                        Chưa cập nhật.
                      </p>
                    </div>
                  </div>
                </div>

                <div
                  class="bg-white rounded-2xl p-6 md:p-8 shadow-sm border border-gray-200 relative overflow-hidden"
                >
                  <div
                    class="absolute top-0 left-0 w-1.5 h-full bg-blue-500"
                  ></div>
                  <div class="flex items-center gap-3 mb-6">
                    <div class="p-2 bg-blue-100 text-blue-600 rounded-lg">
                      <svg
                        class="w-6 h-6"
                        fill="none"
                        stroke="currentColor"
                        viewBox="0 0 24 24"
                      >
                        <path
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          stroke-width="2"
                          d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                        />
                      </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800">
                      Kinh nghiệm làm việc
                    </h3>
                  </div>

                  <div
                    class="prose prose-blue max-w-none text-gray-600 ck-content"
                    v-if="studentProfile.experiences"
                    v-html="studentProfile.experiences"
                  ></div>
                  <p v-else class="text-gray-400 italic">
                    Chưa cập nhật kinh nghiệm.
                  </p>
                </div>

                <div
                  class="bg-white rounded-2xl p-6 md:p-8 shadow-sm border border-gray-200"
                >
                  <div class="mb-8">
                    <div class="flex items-center gap-3 mb-4">
                      <div class="p-2 bg-teal-100 text-teal-600 rounded-lg">
                        <svg
                          class="w-6 h-6"
                          fill="none"
                          stroke="currentColor"
                          viewBox="0 0 24 24"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M19.428 15.428a2 2 0 00-1.022-.547l-2.384-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"
                          />
                        </svg>
                      </div>
                      <h3 class="text-xl font-bold text-gray-800">
                        Dự án tiêu biểu
                      </h3>
                    </div>
                    <div
                      class="prose prose-teal max-w-none text-gray-600 ck-content pl-2 md:pl-4 border-l-2 border-gray-100"
                      v-if="studentProfile.projects"
                      v-html="studentProfile.projects"
                    ></div>
                    <p v-else class="text-gray-400 italic">
                      Chưa cập nhật dự án.
                    </p>
                  </div>

                  <div>
                    <div class="flex items-center gap-3 mb-4">
                      <div class="p-2 bg-indigo-100 text-indigo-600 rounded-lg">
                        <svg
                          class="w-6 h-6"
                          fill="none"
                          stroke="currentColor"
                          viewBox="0 0 24 24"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M12 14l9-5-9-5-9 5 9 5z"
                          />
                          <path
                            d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z"
                          />
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M12 14l9-5-9-5-9 5 9 5zm0 0l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14zm-4 6v-7.5l4-2.222"
                          />
                        </svg>
                      </div>
                      <h3 class="text-xl font-bold text-gray-800">Học vấn</h3>
                    </div>
                    <div
                      class="prose prose-indigo max-w-none text-gray-600 ck-content pl-2 md:pl-4 border-l-2 border-gray-100"
                      v-if="studentProfile.educations"
                      v-html="studentProfile.educations"
                    ></div>
                    <p v-else class="text-gray-400 italic">
                      Chưa cập nhật học vấn.
                    </p>
                  </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                  <div
                    class="bg-white rounded-2xl p-6 shadow-sm border border-gray-200 border-t-4 border-t-orange-400 hover:shadow-md transition-shadow"
                  >
                    <div class="flex items-center gap-2 mb-4">
                      <svg
                        class="w-5 h-5 text-orange-500"
                        fill="none"
                        stroke="currentColor"
                        viewBox="0 0 24 24"
                      >
                        <path
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          stroke-width="2"
                          d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
                        />
                      </svg>
                      <h3 class="font-bold text-gray-800">Chứng chỉ</h3>
                    </div>
                    <div
                      class="prose prose-sm text-gray-600 ck-content"
                      v-if="studentProfile.certifications"
                      v-html="studentProfile.certifications"
                    ></div>
                    <p v-else class="text-gray-400 italic text-sm">Chưa có.</p>
                  </div>

                  <div
                    class="bg-white rounded-2xl p-6 shadow-sm border border-gray-200 border-t-4 border-t-yellow-400 hover:shadow-md transition-shadow"
                  >
                    <div class="flex items-center gap-2 mb-4">
                      <svg
                        class="w-5 h-5 text-yellow-500"
                        fill="none"
                        stroke="currentColor"
                        viewBox="0 0 24 24"
                      >
                        <path
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          stroke-width="2"
                          d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"
                        />
                      </svg>
                      <h3 class="font-bold text-gray-800">Thành tích</h3>
                    </div>
                    <div
                      class="prose prose-sm text-gray-600 ck-content"
                      v-if="studentProfile.archievements"
                      v-html="studentProfile.archievements"
                    ></div>
                    <p v-else class="text-gray-400 italic text-sm">Chưa có.</p>
                  </div>
                </div>
              </template>

              <template v-else>
                <div
                  class="bg-white rounded-2xl p-4 shadow-sm border border-gray-200"
                >
                  <label
                    class="block text-sm font-bold text-gray-700 mb-3 uppercase tracking-wider text-center"
                    >Phương thức cập nhật</label
                  >
                  <div class="flex p-1 bg-gray-100 rounded-xl">
                    <button
                      @click="updateMethod = 'manual'"
                      :class="[
                        'flex-1 py-2.5 rounded-lg text-sm font-bold transition-all',
                        updateMethod === 'manual'
                          ? 'bg-white text-blue-600 shadow-sm'
                          : 'text-gray-500 hover:text-gray-700',
                      ]"
                    >
                      Nhập thủ công
                    </button>
                    <button
                      @click="updateMethod = 'pdf'"
                      :class="[
                        'flex-1 py-2.5 rounded-lg text-sm font-bold transition-all',
                        updateMethod === 'pdf'
                          ? 'bg-white text-blue-600 shadow-sm'
                          : 'text-gray-500 hover:text-gray-700',
                      ]"
                    >
                      Upload PDF (AI Extract)
                    </button>
                  </div>
                </div>

                <div
                  v-if="updateMethod === 'pdf'"
                  class="bg-white rounded-2xl p-8 shadow-sm border border-gray-200 animate-fade-in"
                >
                  <div
                    class="border-2 border-dashed border-gray-300 rounded-2xl p-10 flex flex-col items-center justify-center text-center hover:border-blue-500 hover:bg-blue-50/50 transition-all cursor-pointer relative group"
                  >
                    <input
                      type="file"
                      @change="handleResumeUpload"
                      accept="application/pdf"
                      class="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
                    />
                    <div
                      class="bg-blue-100 p-4 rounded-full mb-4 group-hover:scale-110 transition-transform"
                    >
                      <svg
                        class="w-8 h-8 text-blue-600"
                        fill="none"
                        stroke="currentColor"
                        viewBox="0 0 24 24"
                      >
                        <path
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          stroke-width="2"
                          d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"
                        />
                      </svg>
                    </div>
                    <p class="text-lg font-bold text-gray-700">
                      Chọn file CV (PDF)
                    </p>
                    <p class="text-sm text-gray-500 mt-1">Tối đa 5MB</p>
                  </div>
                  <div
                    v-if="resumeFileName"
                    class="mt-4 flex items-center justify-between p-4 bg-green-50 border border-green-200 rounded-xl"
                  >
                    <div class="flex items-center gap-3">
                      <svg
                        class="w-6 h-6 text-green-600"
                        fill="currentColor"
                        viewBox="0 0 24 24"
                      >
                        <path
                          d="M14 2H6c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V8l-6-6z"
                        />
                      </svg>
                      <span class="font-bold text-gray-900 text-sm">{{
                        resumeFileName
                      }}</span>
                    </div>
                    <button
                      @click="
                        resumeFile = null;
                        resumeFileName = '';
                      "
                      class="text-red-500 hover:text-red-700 text-sm font-semibold"
                    >
                      Xóa
                    </button>
                  </div>
                </div>

                <div v-else class="space-y-6 animate-fade-in">
                  <div
                    class="bg-white rounded-2xl p-6 shadow-sm border border-gray-200"
                  >
                    <h4 class="font-bold text-gray-800 mb-4 border-b pb-2">
                      Thông tin chung
                    </h4>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                      <div class="space-y-1">
                        <label class="text-sm font-semibold text-gray-700"
                          >Họ và tên <span class="text-red-500">*</span></label
                        >
                        <input
                          v-model="formData.name"
                          type="text"
                          :class="{ 'border-red-500': errors.name }"
                          class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl focus:bg-white focus:ring-2 focus:ring-blue-500 outline-none transition-all"
                          placeholder="Nhập họ và tên..."
                        />
                        <p v-if="errors.name" class="text-xs text-red-500">
                          {{ errors.name }}
                        </p>
                      </div>
                      <div class="space-y-1">
                        <label class="text-sm font-semibold text-gray-700"
                          >Chuyên ngành
                          <span class="text-red-500">*</span></label
                        >
                        <input
                          v-model="formData.major"
                          type="text"
                          :class="{ 'border-red-500': errors.major }"
                          class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl focus:bg-white focus:ring-2 focus:ring-blue-500 outline-none transition-all"
                          placeholder="VD: Công nghệ thông tin..."
                        />
                        <p v-if="errors.major" class="text-xs text-red-500">
                          {{ errors.major }}
                        </p>
                      </div>
                      <div class="space-y-1">
                        <label class="text-sm font-semibold text-gray-700"
                          >Năm học (1-6)
                          <span class="text-red-500">*</span></label
                        >
                        <input
                          v-model.number="formData.yearOfStudy"
                          type="number"
                          min="1"
                          max="6"
                          :class="{ 'border-red-500': errors.yearOfStudy }"
                          class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl focus:bg-white focus:ring-2 focus:ring-blue-500 outline-none transition-all"
                          placeholder="VD: 4"
                        />
                        <p
                          v-if="errors.yearOfStudy"
                          class="text-xs text-red-500"
                        >
                          {{ errors.yearOfStudy }}
                        </p>
                      </div>
                      <div class="space-y-1">
                        <label class="text-sm font-semibold text-gray-700"
                          >GPA (0-4) <span class="text-red-500">*</span></label
                        >
                        <input
                          v-model.number="formData.gpa"
                          type="number"
                          step="0.01"
                          min="0"
                          max="4"
                          :class="{ 'border-red-500': errors.gpa }"
                          class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl focus:bg-white focus:ring-2 focus:ring-blue-500 outline-none transition-all"
                          placeholder="VD: 3.2"
                        />
                        <p v-if="errors.gpa" class="text-xs text-red-500">
                          {{ errors.gpa }}
                        </p>
                      </div>
                    </div>
                  </div>

                  <div
                    class="bg-white rounded-2xl p-6 shadow-sm border border-gray-200"
                  >
                    <h4 class="font-bold text-gray-800 mb-4 border-b pb-2">
                      Năng lực & Ngôn ngữ
                    </h4>
                    <div class="space-y-6">
                      <div class="space-y-1">
                        <label class="text-sm font-semibold text-gray-700"
                          >Kỹ năng <span class="text-red-500">*</span></label
                        >
                        <ckeditor
                          v-model="formData.skills"
                          :config="editorConfig"
                        ></ckeditor>
                        <p
                          v-if="errors.skills"
                          class="text-xs text-red-500 mt-1"
                        >
                          {{ errors.skills }}
                        </p>
                      </div>
                      <div class="space-y-1">
                        <label class="text-sm font-semibold text-gray-700"
                          >Ngôn ngữ</label
                        >
                        <ckeditor
                          v-model="formData.languages"
                          :config="editorConfig"
                        ></ckeditor>
                      </div>
                    </div>
                  </div>

                  <div
                    class="bg-white rounded-2xl p-6 shadow-sm border border-gray-200 space-y-6"
                  >
                    <h4 class="font-bold text-gray-800 mb-4 border-b pb-2">
                      Chi tiết hồ sơ
                    </h4>

                    <div class="space-y-1">
                      <label class="text-sm font-semibold text-gray-700"
                        >Kinh nghiệm làm việc
                        <span class="text-red-500">*</span></label
                      >
                      <ckeditor
                        v-model="formData.experiences"
                        :config="editorConfig"
                      ></ckeditor>
                      <p
                        v-if="errors.experiences"
                        class="text-xs text-red-500 mt-1"
                      >
                        {{ errors.experiences }}
                      </p>
                    </div>

                    <div class="space-y-1">
                      <label class="text-sm font-semibold text-gray-700"
                        >Dự án đã làm <span class="text-red-500">*</span></label
                      >
                      <ckeditor
                        v-model="formData.projects"
                        :config="editorConfig"
                      ></ckeditor>
                      <p
                        v-if="errors.projects"
                        class="text-xs text-red-500 mt-1"
                      >
                        {{ errors.projects }}
                      </p>
                    </div>

                    <div class="space-y-1">
                      <label class="text-sm font-semibold text-gray-700"
                        >Học vấn <span class="text-red-500">*</span></label
                      >
                      <ckeditor
                        v-model="formData.educations"
                        :config="editorConfig"
                      ></ckeditor>
                      <p
                        v-if="errors.educations"
                        class="text-xs text-red-500 mt-1"
                      >
                        {{ errors.educations }}
                      </p>
                    </div>

                    <div class="space-y-1">
                      <label class="text-sm font-semibold text-gray-700"
                        >Chứng chỉ</label
                      >
                      <ckeditor
                        v-model="formData.certifications"
                        :config="editorConfig"
                      ></ckeditor>
                    </div>

                    <div class="space-y-1">
                      <label class="text-sm font-semibold text-gray-700"
                        >Thành tích</label
                      >
                      <ckeditor
                        v-model="formData.archievements"
                        :config="editorConfig"
                      ></ckeditor>
                    </div>
                  </div>
                </div>
              </template>
            </div>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap");

.font-sans {
  font-family: "Plus Jakarta Sans", sans-serif;
}

/* Animations */
@keyframes fade-in {
  from {
    opacity: 0;
    transform: translateY(5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.animate-fade-in {
  animation: fade-in 0.3s ease-out forwards;
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 6px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 3px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Styles cho nội dung CKEditor khi hiển thị (View Mode) */
.ck-content ul {
  list-style-type: disc;
  padding-left: 1.5rem;
  margin-bottom: 0.5rem;
}
.ck-content ol {
  list-style-type: decimal;
  padding-left: 1.5rem;
  margin-bottom: 0.5rem;
}
.ck-content p {
  margin-bottom: 0.5rem;
}
.ck-content strong {
  font-weight: 700;
  color: #1e293b;
}
.ck-content a {
  color: #2563eb;
  text-decoration: underline;
}
</style>
