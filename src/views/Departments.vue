<template>
  <div>
    <h1>Department Management</h1>

    <button @click="showAddPopup = true">Add Department</button>

    <div v-if="showAddPopup" class="popup-overlay">
      <div class="popup">
        <h2>Add Department</h2>
        <form @submit.prevent="addDepartment">
          <input type="text" v-model="newDept.dept_id" placeholder="Department ID (e.g. D01)" required /><br>
          <input type="text" v-model="newDept.dept_name" placeholder="Department Name" required /><br><br>
          <button type="submit">Add</button>
          <button type="button" @click="showAddPopup = false">Cancel</button>
        </form>
      </div>
    </div>

    <table>
      <thead>
        <tr>
          <th>Dept ID</th>
          <th>Department Name</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="dept in departments" :key="dept.dept_id">
          <td>{{ dept.dept_id }}</td>
          <td>{{ dept.dept_name }}</td>
          <td>
            <button @click="openEditPopup(dept)">Edit</button>
            <button @click="confirmDelete(dept.dept_id)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>

    <div v-if="showEditPopup" class="popup-overlay">
      <div class="popup">
        <h2>Edit Department</h2>
        <form @submit.prevent="updateDepartment">
          <input type="text" v-model="editedDept.dept_id" placeholder="Dept ID" disabled /><br>
          <input type="text" v-model="editedDept.dept_name" placeholder="Department Name" required /><br><br>
          <button type="submit">Update</button>
          <button type="button" @click="showEditPopup = false">Cancel</button>
        </form>
      </div>
    </div>

    <div v-if="showDeletePopup" class="popup-overlay">
      <div class="popup">
        <h2>Confirm Delete</h2>
        <p>Are you sure you want to delete this department?</p>
        <button @click="deleteDepartment(deleteDeptId)">Yes</button>
        <button @click="showDeletePopup = false">Cancel</button>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      departments: [],
      newDept: {
        dept_id: "",
        dept_name: "",
      },
      editedDept: {
        dept_id: "",
        dept_name: ""
      },
      showAddPopup: false,
      showEditPopup: false,
      showDeletePopup: false,
      deleteDeptId: null,
    };
  },
  methods: {
    fetchDepartments() {
      axios.get("http://localhost/ICT498-week4/department_api.php").then((response) => {
        if (response.data.success) {
          this.departments = response.data.data;
        }
      });
    },
    addDepartment() {
      axios.post("http://localhost/ICT498-week4/department_api.php", this.newDept).then((response) => {
        if (response.data.success) {
          alert(response.data.message);
          this.fetchDepartments();
          this.newDept = { dept_id: "", dept_name: "" };
          this.showAddPopup = false;
        }
      });
    },
    openEditPopup(dept) {
      this.editedDept = { ...dept };
      this.showEditPopup = true;
    },
    updateDepartment() {
      axios.put("http://localhost/ICT498-week4/department_api.php", this.editedDept).then((response) => {
        if (response.data.success) {
          alert(response.data.message);
          this.fetchDepartments();
          this.showEditPopup = false;
        }
      });
    },
    confirmDelete(id) {
      this.deleteDeptId = id;
      this.showDeletePopup = true;
    },
    deleteDepartment(id) {
      axios.delete("http://localhost/ICT498-week4/department_api.php", {
        data: { dept_id: id },
      }).then((response) => {
        if (response.data.success) {
          alert(response.data.message);
          this.fetchDepartments();
          this.showDeletePopup = false;
        }
      });
    },
  },
  mounted() {
    this.fetchDepartments();
  },
};
</script>