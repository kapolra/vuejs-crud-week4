<template>
  <div>
    <h1>Customer Management</h1>

    <!-- ปุ่มเพิ่มข้อมูล -->
    <button @click="showAddPopup = true">Add Customer</button>

    <!-- Popup สำหรับเพิ่มข้อมูล -->
    <div v-if="showAddPopup" class="popup-overlay">
      <div class="popup">
        <h2>Add Customer</h2>
        <form @submit.prevent="addCustomer">
          <input type="text" v-model="newCustomer.FirstName" placeholder="First Name" required /><br>
          <input type="text" v-model="newCustomer.LastName" placeholder="Last Name" required /><br>
          <input type="text" v-model="newCustomer.PhoneNumber" placeholder="Phone Number" required /><br>
          <input type="text" v-model="newCustomer.Username" placeholder="Username" required /><br>
          <input type="password" v-model="newCustomer.Password" placeholder="Password" required /><br><br>
          <button type="submit">Add</button>
          <button type="button" @click="showAddPopup = false">Cancel</button>
        </form>
      </div>
    </div>

    <!-- ตารางแสดงข้อมูล -->
    <table border="1">
      <thead>
        <tr>
          <th>Customer ID</th>
          <th>First Name</th>
          <th>Last Name</th>
          <th>Phone Number</th>
          <th>Username</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="customer in customers" :key="customer.CustomerID">
          <td>{{ customer.CustomerID }}</td>
          <td>{{ customer.FirstName }}</td>
          <td>{{ customer.LastName }}</td>
          <td>{{ customer.PhoneNumber }}</td>
          <td>{{ customer.Username }}</td>
          <td>
            <button @click="openEditPopup(customer)">Edit</button>
            <button @click="confirmDelete(customer.CustomerID)">Delete</button>
          </td>
        </tr>
      </tbody>
    </table>

    <!-- Popup สำหรับแก้ไขข้อมูล -->
    <div v-if="showEditPopup" class="popup-overlay">
      <div class="popup">
        <h2>Edit Customer</h2>
        <form @submit.prevent="updateCustomer">
          <input type="text" v-model="editedCustomer.FirstName" placeholder="First Name" required /><br>
          <input type="text" v-model="editedCustomer.LastName" placeholder="Last Name" required /><br>
          <input type="text" v-model="editedCustomer.PhoneNumber" placeholder="Phone Number" required /><br>
          <input type="text" v-model="editedCustomer.Username" placeholder="Username" required /><br><br>
          <button type="submit">Update</button>
          <button type="button" @click="showEditPopup = false">Cancel</button>
        </form>
      </div>
    </div>

    <!-- Popup ยืนยันการลบ -->
    <div v-if="showDeletePopup" class="popup-overlay">
      <div class="popup">
        <h2>Confirm Delete</h2>
        <p>Are you sure you want to delete this customer?</p>
        <button @click="deleteCustomer(deleteCustomerId)">Yes</button>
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
      customers: [],
      newCustomer: {
        FirstName: "",
        LastName: "",
        PhoneNumber: "",
        Username: "",
        Password: "",
      },
      editedCustomer: {},
      showAddPopup: false,
      showEditPopup: false,
      showDeletePopup: false,
      deleteCustomerId: null,
    };
  },
  methods: {
    fetchCustomers() {
      axios.get("http://localhost/ICT498-week4/customer_api.php").then((response) => {
        if (response.data.success) {
          this.customers = response.data.data;
        }
      });
    },
    addCustomer() {
      axios.post("http://localhost/ICT498-week4/customer_api.php", this.newCustomer).then((response) => {
        if (response.data.success) {
          alert(response.data.message);
          this.fetchCustomers();
          this.newCustomer = {
            FirstName: "",
            LastName: "",
            PhoneNumber: "",
            Username: "",
            Password: "",
          };
          this.showAddPopup = false;
        }
      });
    },
    openEditPopup(customer) {
      this.editedCustomer = { ...customer };
      this.showEditPopup = true;
    },
    updateCustomer() {
      axios.put("http://localhost/ICT498-week4/customer_api.php", this.editedCustomer).then((response) => {
        if (response.data.success) {
          alert(response.data.message);
          this.fetchCustomers();
          this.showEditPopup = false;
        }
      });
    },
    confirmDelete(CustomerID) {
      this.deleteCustomerId = CustomerID;
      this.showDeletePopup = true;
    },
    deleteCustomer(CustomerID) {
      axios.delete("http://localhost/ICT498-week4/customer_api.php", {
        data: { CustomerID },
      }).then((response) => {
        if (response.data.success) {
          alert(response.data.message);
          this.fetchCustomers();
          this.showDeletePopup = false;
        }
      });
    },
  },
  mounted() {
    this.fetchCustomers();
  },
};
</script>

<style>
/* 1. Global & Container Setup */
h1 {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #2c3e50;
  text-align: center;
  margin-bottom: 20px;
}

/* 2. Button Styling */
button {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
  margin: 4px;
}

/* Add Button (Primary) */
button[@click="showAddPopup = true"], 
button[type="submit"] {
  background-color: #3498db;
  color: white;
}

button[type="submit"]:hover {
  background-color: #2980b9;
}

/* Edit Button */
button:nth-of-type(1) {
  background-color: #f39c12;
  color: white;
}

/* Delete Button */
button:nth-of-type(2) {
  background-color: #e74c3c;
  color: white;
}

/* Cancel Button */
button[type="button"] {
  background-color: #95a5a6;
  color: white;
}

button:hover {
  opacity: 0.85;
  transform: translateY(-1px);
}

/* 3. Table Styling */
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
  background-color: white;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  border-radius: 8px;
  overflow: hidden;
  border: none !important; /* Overriding border="1" */
}

th {
  background-color: #34495e;
  color: white;
  font-weight: 600;
  text-transform: uppercase;
  font-size: 14px;
  padding: 12px 15px;
}

td {
  padding: 12px 15px;
  border-bottom: 1px solid #ecf0f1;
  color: #34495e;
}

tr:hover {
  background-color: #f8f9fa;
}

/* 4. Popup & Overlay */
.popup-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5); /* พื้นหลังมืดลงให้ดูโฟกัส */
  backdrop-filter: blur(4px); /* เอฟเฟกต์เบลอหลัง */
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.popup {
  background: white;
  padding: 30px;
  border-radius: 12px;
  width: 350px;
  text-align: center;
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

.popup h2 {
  margin-top: 0;
  color: #2c3e50;
  font-size: 1.5rem;
  margin-bottom: 20px;
}

/* 5. Form Input Styling */
.popup input {
  width: 90%;
  padding: 10px;
  margin-bottom: 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
  outline: none;
}

.popup input:focus {
  border-color: #3498db;
  box-shadow: 0 0 5px rgba(52, 152, 219, 0.3);
}

/* Responsive */
@media (max-width: 768px) {
  table {
    font-size: 12px;
  }
  .popup {
    width: 80%;
  }
}
</style>