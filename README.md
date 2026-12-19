# Hospital-Management-System
import csv
import os

PATIENT_FILE = "patients.csv"
APPOINTMENT_FILE = "appointments.csv"

# Add patient
def add_patient():
    patient_id = input("Enter Patient ID: ")
    name = input("Enter Patient Name: ")
    age = input("Enter Age: ")
    gender = input("Enter Gender: ")
    disease = input("Enter Disease: ")
    phone = input("Enter Phone Number: ")

    file_exists = os.path.exists(PATIENT_FILE)

    with open(PATIENT_FILE, "a", newline="") as file:
        writer = csv.writer(file)

        if not file_exists:
            writer.writerow([
                "Patient ID", "Name", "Age",
                "Gender", "Disease", "Phone"
            ])

        writer.writerow([
            patient_id, name, age,
            gender, disease, phone
        ])

    print("Patient added successfully!")


# View patients
def view_patients():
    if not os.path.exists(PATIENT_FILE):
        print("No patient records found!")
        return

    with open(PATIENT_FILE, "r") as file:
        reader = csv.reader(file)

        for row in reader:
            print(" | ".join(row))


# Search patient
def search_patient():
    patient_id = input("Enter Patient ID to search: ")

    if not os.path.exists(PATIENT_FILE):
        print("No patient records found!")
        return

    found = False

    with open(PATIENT_FILE, "r") as file:
        reader = csv.DictReader(file)

        for patient in reader:
            if patient["Patient ID"] == patient_id:
                print("\nPatient Details:")
                for key, value in patient.items():
                    print(key, ":", value)

                found = True
                break

    if not found:
        print("Patient not found!")


# Display doctors
def view_doctors():
    doctors = [
        ["101", "Dr. Ravi", "Cardiologist"],
        ["102", "Dr. Priya", "Dermatologist"],
        ["103", "Dr. Kumar", "Neurologist"],
        ["104", "Dr. Anjali", "Pediatrician"]
    ]

    print("\nDoctor Details")
    print("-" * 45)

    for doctor in doctors:
        print(
            "ID:", doctor[0],
            "| Name:", doctor[1],
            "| Specialization:", doctor[2]
        )


# Book appointment
def book_appointment():
    patient_id = input("Enter Patient ID: ")
    doctor_name = input("Enter Doctor Name: ")
    date = input("Enter Appointment Date: ")

    file_exists = os.path.exists(APPOINTMENT_FILE)

    with open(APPOINTMENT_FILE, "a", newline="") as file:
        writer = csv.writer(file)

        if not file_exists:
            writer.writerow([
                "Patient ID", "Doctor Name", "Date"
            ])

        writer.writerow([
            patient_id, doctor_name, date
        ])

    print("Appointment booked successfully!")


# View appointments
def view_appointments():
    if not os.path.exists(APPOINTMENT_FILE):
        print("No appointments found!")
        return

    with open(APPOINTMENT_FILE, "r") as file:
        reader = csv.reader(file)

        for row in reader:
            print(" | ".join(row))


# Main menu
while True:

    print("\n===== HOSPITAL MANAGEMENT SYSTEM =====")
    print("1. Add Patient")
    print("2. View Patients")
    print("3. Search Patient")
    print("4. View Doctors")
    print("5. Book Appointment")
    print("6. View Appointments")
    print("7. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        add_patient()

    elif choice == "2":
        view_patients()

    elif choice == "3":
        search_patient()

    elif choice == "4":
        view_doctors()

    elif choice == "5":
        book_appointment()

    elif choice == "6":
        view_appointments()

    elif choice == "7":
        print("Thank you for using Hospital Management System!")
        break

    else:
        print("Invalid choice! Please try again.")
