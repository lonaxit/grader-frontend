<template>
  <div class="col-sm-12 col-xl-12">
    <div class="bg-light rounded h-100 p-4">
      <h6 class="mb-4">Search Students</h6>

      <div class="search-container">
        <form @submit.prevent="searchStudents">
          <input
            type="text"
            v-model="name"
            class="search-input"
            placeholder="Search student by name..."
          />
          <button type="submit" class="search-button">Search</button>
        </form>
      </div>

      <div><hr /></div>

      <div v-if="loading">
        <p>Searching ...</p>
      </div>

      <div v-else>
        <table class="table">
          <thead>
            <tr>
              <th scope="col">Surname</th>
              <th scope="col">First</th>
              <th scope="col">Othername</th>
              <th scope="col">Username</th>
              <th scope="col">Admission Number</th>
              <th scope="col">Shool ID</th>
              <th scope="col">Action</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="student in students" :key="student.id">
              <td>{{ student.sur_name }}</td>
              <td>{{ student.first_name }}</td>
              <td>{{ student.other_name }}</td>
              <td>{{ student.username }}</td>
              <td>{{ student.admission_number }}</td>
              <td>{{ student.admission_numbertring }}</td>
              <td>
                <router-link
                  :to="'/student-profile/' + student.id"
                  class="view-button"
                >
                  View
                </router-link>
                <button class="enroll-button" @click="openEnrollModal(student)">
                  Enroll
                </button>
              </td>
            </tr>
            <tr v-if="searched && students.length === 0">
              <td colspan="7" class="text-center">No students found.</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Enroll Modal -->
    <div v-if="showModal" class="modal-overlay" @click.self="closeEnrollModal">
      <div class="modal-box">
        <div class="modal-header-row">
          <h5 class="mb-0">
            Enroll
            <span v-if="selectedStudent">
              {{ selectedStudent.sur_name }} {{ selectedStudent.first_name }}
            </span>
          </h5>
          <button class="close-button" @click="closeEnrollModal">&times;</button>
        </div>

        <form @submit.prevent="handleSubmit">
          <div class="form-floating mb-3">
            <select
              v-model="selectedTerm"
              class="form-select"
              id="modalTermSelect"
              aria-label="Term select"
            >
              <option v-for="term in terms" :key="term.id" :value="term.id">
                {{ term.name }}
              </option>
            </select>
            <label for="modalTermSelect">Term</label>
          </div>

          <div class="form-floating mb-3">
            <select
              v-model="selectedSession"
              class="form-select"
              id="modalSessionSelect"
              aria-label="Session select"
            >
              <option
                v-for="session in sessions"
                :key="session.id"
                :value="session.id"
              >
                {{ session.name }}
              </option>
            </select>
            <label for="modalSessionSelect">Session</label>
          </div>

          <div class="form-floating mb-3">
            <select
              v-model="selectedClass"
              class="form-select"
              id="modalClassSelect"
              aria-label="Class select"
            >
              <option v-for="room in classes" :key="room.id" :value="room.id">
                {{ room.class_name }}
              </option>
            </select>
            <label for="modalClassSelect">Class</label>
          </div>

          <div class="form-floating mb-3">
            <input
              type="number"
              class="form-control"
              id="modalAdmissionNumber"
              placeholder="Admission Number"
              v-model="admission_number"
            />
            <label for="modalAdmissionNumber">Admission Number</label>
          </div>

          <div class="modal-actions">
            <button
              type="button"
              class="btn btn-secondary"
              @click="closeEnrollModal"
            >
              Cancel
            </button>
            <button
              type="submit"
              :disabled="submitting"
              class="btn btn-primary"
            >
              {{ submitting ? "Submitting..." : "Submit" }}
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import { mapActions, mapGetters } from "vuex";
export default {
  name: "SearchStudent",
  data() {
    return {
      name: "",
      loading: false,
      searched: false,
      // modal state
      showModal: false,
      submitting: false,
      selectedStudent: null,
      selectedClass: "",
      selectedSession: "",
      selectedTerm: "",
      admission_number: "",
    };
  },
  computed: {
    ...mapGetters({
      students: "GET_SEARCHED_USERS",
      sessions: "GET_SESSIONS",
      classes: "GET_CLASSES",
      terms: "GET_TERMS",
    }),
  },
  methods: {
    ...mapActions([
      "SEARCH_USER",
      "ADD_ENROLLMENT",
      "ALL_SESSIONS",
      "ALL_CLASSES",
      "ALL_TERMS",
    ]),

    searchStudents() {
      if (!this.name) {
        return;
      }
      this.loading = true;
      this.SEARCH_USER(this.name)
        .then(() => {
          this.loading = false;
          this.searched = true;
          this.$notify({
            title: "SEARCH COMPLETE",
            text: "Search found",
            duration: 5000,
            type: "success",
            width: "100%",
          });
        })
        .catch((err) => {
          console.log(err);
          this.loading = false;
          this.searched = true;
          this.$notify({
            title: "ERROR",
            text: "An error has occured!",
            duration: 5000,
            type: "error",
            width: "100%",
          });
        });
    },

    openEnrollModal(student) {
      this.selectedStudent = student;
      this.selectedClass = "";
      this.selectedSession = "";
      this.selectedTerm = "";
      this.admission_number = student.admission_number || "";
      this.showModal = true;
    },

    closeEnrollModal() {
      this.showModal = false;
      this.selectedStudent = null;
    },

    handleSubmit() {
      this.submitting = true;

      if (this.selectedClass === "") {
        this.submitting = false;
        this.$notify({
          title: "Error",
          text: "Select a class",
          duration: 5000,
          type: "error",
          width: "100%",
        });
        return;
      }
      if (this.selectedSession === "") {
        this.submitting = false;
        this.$notify({
          title: "Error",
          text: "Select a session",
          duration: 5000,
          type: "error",
          width: "100%",
        });
        return;
      }
      if (this.selectedTerm === "") {
        this.submitting = false;
        this.$notify({
          title: "Error",
          text: "Select a term",
          duration: 5000,
          type: "error",
          width: "100%",
        });
        return;
      }
      if (this.admission_number === "") {
        this.submitting = false;
        this.$notify({
          title: "Error",
          text: "Enter Admission Number",
          duration: 5000,
          type: "error",
          width: "100%",
        });
        return;
      }

      // data
      const payload = {
        term: this.selectedTerm,
        session: this.selectedSession,
        class_room: this.selectedClass,
        student: this.admission_number,
      };

      this.ADD_ENROLLMENT(payload)
        .then((res) => {
          this.submitting = false;
          this.closeEnrollModal();
          this.$notify({
            title: "SUCCESS",
            text: "Enrollment Added!",
            duration: 5000,
            type: "success",
            width: "100%",
          });
        })
        .catch((err) => {
          this.submitting = false;
          console.log(err);
          this.$notify({
            title: "ERROR",
            text: "An error has occured!",
            duration: 5000,
            type: "error",
            width: "100%",
          });
        });
    },
  },
  mounted() {
    this.ALL_TERMS();
    this.ALL_CLASSES();
    this.ALL_SESSIONS();
  },
};
</script>

<style scoped>
.search-container {
  display: flex;
  align-items: center;
  margin-top: 20px;
}

.search-input {
  border: 1px solid #ccc;
  outline: none;
  padding: 10px 15px;
  flex: 1;
  border-radius: 25px 0 0 25px;
  font-size: 16px;
}

.search-button {
  background-color: #007bff;
  border: none;
  outline: none;
  color: white;
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 0 25px 25px 0;
  font-size: 16px;
  transition: background-color 0.3s ease;
}

.search-button:hover {
  background-color: #0056b3;
}

.search-button:active {
  transform: scale(0.95);
}

.view-button {
  padding: 5px 10px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  text-decoration: none;
}

.view-button:hover {
  background-color: #0056b3;
}

.enroll-button {
  margin-left: 8px;
  padding: 5px 10px;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.enroll-button:hover {
  background-color: #1e7e34;
}

/* Modal */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1050;
}

.modal-box {
  background-color: #fff;
  border-radius: 8px;
  padding: 24px;
  width: 100%;
  max-width: 450px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.modal-header-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.close-button {
  background: none;
  border: none;
  font-size: 24px;
  line-height: 1;
  cursor: pointer;
  color: #666;
}

.close-button:hover {
  color: #000;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}
</style>
