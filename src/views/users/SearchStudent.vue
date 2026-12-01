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
              </td>
            </tr>
            <tr v-if="searched && students.length === 0">
              <td colspan="5" class="text-center">No students found.</td>
            </tr>
          </tbody>
        </table>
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
    };
  },
  computed: {
    ...mapGetters({ students: "GET_SEARCHED_USERS" }),
  },
  methods: {
    ...mapActions(["SEARCH_USER"]),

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
</style>
