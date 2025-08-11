# Hospital-Management-System
-- --------------------------------------------------------
-- phpMyAdmin SQL Dump
-- Version 5.2.0
-- https://www.phpmyadmin.net/
--
-- Host: 127.0.0.1
-- Generation Time: Aug 06, 2025 at 10:18 PM
-- Server version: 10.4.24-MariaDB
-- PHP Version: 8.1.6
-- --------------------------------------------------------

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

-- --------------------------------------------------------
-- Database: `med` → `hospital`
-- Renamed for clarity
-- --------------------------------------------------------

-- --------------------------------------------------------
-- Table: appointments
-- Original: appoin
-- --------------------------------------------------------
CREATE TABLE `appointments` (
  `appointment_id` int(9) NOT NULL,
  `patient_name` varchar(150) NOT NULL,
  `department_name` varchar(150) NOT NULL,
  `doctor_name` varchar(150) NOT NULL,
  `phone_number` int(15) NOT NULL,
  `email` varchar(100) NOT NULL,
  `time_slot` varchar(300) NOT NULL,
  `visit_type` varchar(15) NOT NULL,
  `patient_age` int(3) NOT NULL,
  `day` varchar(100) NOT NULL,
  `note` varchar(300) NOT NULL,
  `status` varchar(30) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `appointments` (`appointment_id`, `patient_name`, `department_name`, `doctor_name`, `phone_number`, `email`, `time_slot`, `visit_type`, `patient_age`, `day`, `note`, `status`) VALUES
(15, 'Mohammed Ali', 'Cardiology Department', 'Mariam Abdul-Samad', 77362792, 'ahmed@gmail.com', 'From 16:35:00 to 22:33:00', 'Follow-up', 20, 'Thursday', 'hghgh', 'Completed');

-- --------------------------------------------------------
-- Table: departments
-- Original: department
-- --------------------------------------------------------
CREATE TABLE `departments` (
  `department_id` int(9) NOT NULL,
  `department_name` varchar(128) NOT NULL,
  `status` varchar(15) NOT NULL,
  `description` varchar(300) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `departments` (`department_id`, `department_name`, `status`, `description`) VALUES
(2, 'Neurology Department', 'Inactive', 'Diagnoses and treats brain, nerve, epilepsy, and stroke diseases'),
(3, 'Internal Medicine', 'Active', 'Manages digestive system, liver, kidney, hypertension, and diabetes'),
(4, 'Cardiology Department', 'Active', 'Specializes in heart examination, arterial diseases, angina, and blood pressure'),
(5, 'Dermatology Department', 'Active', 'Treats skin problems, allergies, acne, burns, and chronic skin diseases'),
(6, 'Orthopedics and Joints', 'Active', 'Specializes in fractures, joint inflammation, and back/neck pain'),
(7, 'Psychiatry Department', 'Active', 'Provides psychological support and treatment for anxiety, depression, and mental disorders');

-- --------------------------------------------------------
-- Table: doctors
-- Original: doctor
-- --------------------------------------------------------
CREATE TABLE `doctors` (
  `doctor_id` int(11) NOT NULL,
  `first_name` varchar(128) DEFAULT NULL,
  `last_name` varchar(128) NOT NULL,
  `username` varchar(128) NOT NULL,
  `email` varchar(128) NOT NULL,
  `password` varchar(300) NOT NULL,
  `gender` text DEFAULT NULL,
  `address` varchar(500) NOT NULL,
  `country` varchar(128) NOT NULL,
  `city` varchar(128) NOT NULL,
  `phone_number` int(30) NOT NULL,
  `image` varchar(64) DEFAULT NULL,
  `note` varchar(300) NOT NULL,
  `status` text NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `doctors` (`doctor_id`, `first_name`, `last_name`, `username`, `email`, `password`, `gender`, `address`, `country`, `city`, `phone_number`, `image`, `note`, `status`) VALUES
(2, 'Anas', 'Al-Jaadi', 'anas', 'anas65@gmail.com', '$2y$10$8Roohacc7B9rMrZVXEUwS..4IIqhhRjHCqKlxp.xKiheWxhvd2c8u', 'Male', 'Taiz - Sana', 'Yemen', 'Taiz', 223222, 'anas.jpg', 'Orthopedics and Joints', 'Active'),
(4, 'Mariam', 'Abdul-Samad', 'mariam', 'mariam@gmail.com', '$2y$10$Be.rJA71CfZyRWGitKqT0ehS4uF7SK7LW3Tfz0wFxccrS4qtYATwu', 'Female', 'Taiz - Wadi Al-Qadi', 'Yemen', 'Taiz', 77362792, 'mariam.jpg', 'Orthopedics and Joints', 'Active'),
(7, 'Raghad', 'Khalid', 'raghad', 'anas65@gmail.com', '$2y$10$q23i5d4ZSZaCMzaP1j.3Ouh3Q7LrXXhmXTIJliE32Wh3QMcueJXNq', 'Female', 'Taiz - Al-Husba', 'Yemen', 'Taiz', 223222, 'Screenshot_٢٠٢٥٠٢١٦-٢٢٥٨٣٦~2.png', 'Cardiology', 'Active'),
(8, 'Ezz', 'Abdul-Salam', 'eaz', 'mhmdalwafi7@gmail.com', '$2y$10$7IWWJpdyaTlElWTCiv5eX.qKMueUbtcOLtNh5rhf2tb4vbQ/SHuem', 'Male', 'Taiz - Sana', 'Yemen', 'Taiz', 70868647, 'moh.jpg', 'Psychiatrist', 'Active');

-- --------------------------------------------------------
-- Table: doctor_ratings (aggregate ratings)
-- --------------------------------------------------------
CREATE TABLE `doctor_ratings` (
  `id` int(11) NOT NULL,
  `doctor_id` int(11) NOT NULL,
  `rating` int(11) NOT NULL,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp()
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `doctor_ratings` (`id`, `doctor_id`, `rating`, `created_at`) VALUES
(1, 3, 3, '2025-06-18 10:45:26'),
(2, 3, 1, '2025-06-18 10:45:59');

-- --------------------------------------------------------
-- Table: modules
-- --------------------------------------------------------
CREATE TABLE `modules` (
  `module_id` int(11) NOT NULL,
  `module_name` varchar(100) NOT NULL,
  `description` text DEFAULT NULL,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp()
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table: notifications
-- --------------------------------------------------------
CREATE TABLE `notifications` (
  `notification_id` int(11) NOT NULL,
  `title` varchar(255) NOT NULL,
  `message` text NOT NULL,
  `user_id` int(11) DEFAULT NULL,
  `type` varchar(50) DEFAULT 'info',
  `is_read` tinyint(1) DEFAULT 0,
  `created_at` datetime DEFAULT current_timestamp(),
  `role_key` varchar(50) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `notifications` (`notification_id`, `title`, `message`, `user_id`, `type`, `is_read`, `created_at`, `role_key`) VALUES
(1, 'New Schedule Added', 'User Nehal Al-Sharjabi added a new schedule: Thursday from 23:03 to 01:09', NULL, 'info', 1, '2025-08-02 01:10:27', 'admin'),
(2, 'New Schedule Added', 'User Nehal Al-Sharjabi added a new schedule: Thursday from 23:03 to 01:09', NULL, 'info', 1, '2025-08-02 01:10:31', 'admin'),
(8, 'New Department Added', 'User Anas Al-Jaadi added a new department: Ophthalmology Department', NULL, 'info', 1, '2025-08-02 15:32:48', 'admin,data baser'),
(18, 'New Schedule Added', 'User Mohammed Al-Wafi added a new schedule: Sunday from 22:05 to 14:03', NULL, 'info', 1, '2025-08-03 22:03:16', 'admin');

-- --------------------------------------------------------
-- Table: pages
-- --------------------------------------------------------
CREATE TABLE `pages` (
  `page_id` int(11) NOT NULL,
  `page_name` varchar(128) NOT NULL,
  `page_title` varchar(150) NOT NULL,
  `status` varchar(10) NOT NULL,
  `del_opt` int(1) NOT NULL DEFAULT 0
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `pages` (`page_id`, `page_name`, `page_title`, `status`, `del_opt`) VALUES
(1, 'doctors.php', 'Doctors Page', '1', 0),
(2, 'users.php', 'Users Page', '1', 0),
(3, 'patients.php', 'Patients Page', '1', 0),
(4, 'departments.php', 'Departments Page', '1', 0),
(5, 'roles-permissions.php', 'Roles and Permissions', '1', 0),
(6, 'settings.php', 'Settings', 'Active', 0),
(7, 'schedule.php', 'Doctors Schedule', 'Active', 0),
(8, 'reviews.php', 'Reports', 'Active', 0),
(9, 'appointments.php', 'Medical Appointments', 'Active', 0),
(11, 'activities.php', 'Notifications', 'Active', 0),
(12, 'menu.php', 'Main Menu', 'Active', 0);

-- --------------------------------------------------------
-- Table: patients
-- --------------------------------------------------------
CREATE TABLE `patients` (
  `patient_id` int(9) NOT NULL,
  `first_name` varchar(128) NOT NULL,
  `last_name` varchar(128) NOT NULL,
  `username` varchar(128) NOT NULL,
  `password` varchar(300) NOT NULL,
  `email` varchar(100) NOT NULL,
  `birth_date` date NOT NULL,
  `gender` varchar(10) NOT NULL,
  `address` varchar(300) NOT NULL,
  `department_name` varchar(128) NOT NULL,
  `phone_number` varchar(24) NOT NULL,
  `status` varchar(10) NOT NULL,
  `image` varchar(300) NOT NULL,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp()
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `patients` (`patient_id`, `first_name`, `last_name`, `username`, `password`, `email`, `birth_date`, `gender`, `address`, `department_name`, `phone_number`, `status`, `image`, `created_at`) VALUES
(4, 'Saed', 'Qasim', 'saeed', '$2y$10$RNo0xdQK3GGGU/0ooDVN2eaH/BoDp265OUCuupqecWCml6Ngo8JZC', 'saeeed@email.com', '2025-07-16', 'Male', 'Taiz - Wadi Al-Qadi', 'Cardiology Department', '70868647', 'Active', '', '2025-07-03 23:54:10'),
(5, 'Rahaf', 'Al-Wafi', 'rahaf', '$2y$10$uXF76qtQdv5bE4zfwP7ND./OxMzKa4OwA1eu1X1.XZxv52Qncl12m', 'rahaf@gmail.com', '2025-07-06', 'Female', 'Al-Husba', 'Internal Medicine', '77362792', 'Active', '', '2025-07-03 23:54:10');

-- --------------------------------------------------------
-- Table: permissions
-- --------------------------------------------------------
CREATE TABLE `permissions` (
  `permission_id` int(11) NOT NULL,
  `permission_name` varchar(50) NOT NULL,
  `description` text DEFAULT NULL,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp()
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table: page_role_permissions (prv)
-- --------------------------------------------------------
CREATE TABLE `page_role_permissions` (
  `permission_id` int(11) NOT NULL,
  `page_id` int(11) NOT NULL,
  `user_id` int(11) DEFAULT NULL,
  `role_id` int(11) DEFAULT NULL,
  `can_view` int(1) DEFAULT 1,
  `can_add` int(1) NOT NULL DEFAULT 0,
  `can_edit` int(1) NOT NULL DEFAULT 0,
  `can_delete` int(1) NOT NULL DEFAULT 0,
  `can_print` int(1) NOT NULL DEFAULT 0
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `page_role_permissions` (`permission_id`, `page_id`, `user_id`, `role_id`, `can_view`, `can_add`, `can_edit`, `can_delete`, `can_print`) VALUES
(141, 1, NULL, 1, 1, 1, 1, 1, 1),
(142, 2, NULL, 1, 1, 1, 1, 1, 1),
(197, 1, NULL, 4, 1, 1, 1, 1, 0),
(226, 1, NULL, 2, 1, 0, 0, 1, 1);

-- --------------------------------------------------------
-- Table: ratings (patient feedback)
-- --------------------------------------------------------
CREATE TABLE `ratings` (
  `rating_id` int(11) NOT NULL,
  `patient_id` int(11) NOT NULL,
  `doctor_id` int(11) NOT NULL,
  `rating` tinyint(4) NOT NULL,
  `comment` text DEFAULT NULL,
  `created_at` datetime DEFAULT current_timestamp()
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- --------------------------------------------------------
-- Table: roles
-- --------------------------------------------------------
CREATE TABLE `roles` (
  `role_id` int(9) NOT NULL,
  `role_key` varchar(50) NOT NULL,
  `role_name` varchar(50) NOT NULL,
  `description` varchar(300) NOT NULL,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp()
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `roles` (`role_id`, `role_key`, `role_name`, `description`, `created_at`) VALUES
(1, 'admin', 'System Administrator', '', '2025-07-06 20:48:44'),
(2, 'doctor', 'Doctor', '', '2025-07-06 20:50:25'),
(3, 'data_baser', 'Database Manager', '', '2025-07-08 21:53:14'),
(4, 'reception', 'Receptionist', '', '2025-07-07 19:48:52');

-- --------------------------------------------------------
-- Table: schedules
-- --------------------------------------------------------
CREATE TABLE `schedules` (
  `schedule_id` int(9) NOT NULL,
  `doctor_id` int(11) DEFAULT NULL,
  `doctor_name` varchar(128) DEFAULT NULL,
  `department_name` varchar(128) NOT NULL DEFAULT 'Not Available',
  `days` varchar(200) NOT NULL,
  `start_time` time NOT NULL,
  `end_time` time NOT NULL,
  `status` varchar(11) NOT NULL,
  `note` varchar(500) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `schedules` (`schedule_id`, `doctor_id`, `doctor_name`, `department_name`, `days`, `start_time`, `end_time`, `status`, `note`) VALUES
(4, 5, 'Nehal Abdul-Wahab', 'Not Available', 'Monday', '16:35:00', '22:33:00', 'Active', ''),
(5, 5, 'Nehal Abdul-Wahab', 'Not Available', 'Thursday', '09:16:00', '14:20:00', 'Active', ''),
(7, 4, 'Mariam Abdul-Samad', 'Not Available', 'Tuesday', '22:17:00', '07:20:00', 'Active', '');

-- --------------------------------------------------------
-- Table: settings
-- --------------------------------------------------------
CREATE TABLE `settings` (
  `settings_id` int(9) NOT NULL,
  `hospital_name` varchar(150) NOT NULL,
  `country` varchar(50) NOT NULL,
  `city` varchar(50) NOT NULL,
  `address` varchar(300) NOT NULL,
  `image` varchar(300) NOT NULL,
  `email` varchar(300) NOT NULL,
  `const_num` varchar(30) NOT NULL,
  `phone_number` varchar(30) NOT NULL,
  `fax` varchar(30) NOT NULL,
  `website_url` varchar(300) NOT NULL,
  `updated_at` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `founded_year` year(4) DEFAULT 1995
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `settings` (`settings_id`, `hospital_name`, `country`, `city`, `address`, `image`, `email`, `const_num`, `phone_number`, `fax`, `website_url`, `updated_at`, `founded_year`) VALUES
(1, 'Gaza General Hospital', 'Yemen', 'Taiz', 'Yemen - Taiz - 26th Street', 'moh.jpg', 'mhmd4@gmail.com', '754289', '223222', '08_9876', 'https://www.mohammed.com', '2025-08-04 14:19:57', 2003);

-- --------------------------------------------------------
-- Table: users
-- --------------------------------------------------------
CREATE TABLE `users` (
  `user_id` int(11) NOT NULL,
  `first_name` varchar(128) NOT NULL,
  `last_name` varchar(128) NOT NULL,
  `username` varchar(128) NOT NULL,
  `password` varchar(300) NOT NULL,
  `phone_number` int(20) NOT NULL,
  `status` text NOT NULL,
  `del_opt` tinyint(1) NOT NULL DEFAULT 0,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  `email` varchar(128) NOT NULL,
  `role_name` varchar(50) NOT NULL,
  `image` varchar(500) NOT NULL,
  `role_id` int(11) DEFAULT NULL,
  `role_key` varchar(50) NOT NULL,
  `address` varchar(300) NOT NULL,
  `birth_date` date DEFAULT NULL,
  `university` varchar(200) NOT NULL,
  `major` varchar(100) NOT NULL,
  `program` varchar(50) NOT NULL,
  `grade` varchar(50) NOT NULL,
  `academic_start_date` date DEFAULT NULL,
  `academic_end_date` date DEFAULT NULL,
  `company_name` varchar(200) NOT NULL,
  `company_address` varchar(200) NOT NULL,
  `experience_job` varchar(100) NOT NULL,
  `experience_start_date` date DEFAULT NULL,
  `experience_end_date` date DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO `users` (`user_id`, `first_name`, `last_name`, `username`, `password`, `phone_number`, `status`, `del_opt`, `created_at`, `email`, `role_name`, `image`, `role_id`, `role_key`, `address`, `birth_date`, `university`, `major`, `program`, `grade`, `academic_start_date`, `academic_end_date`, `company_name`, `company_address`, `experience_job`, `experience_start_date`, `experience_end_date`) VALUES
(1, 'Mohammed', 'Al-Wafi', 'mohammed', '$2y$10$3m.CpSSrD0zkuL6mSKz0ROzyuo2w.3FWZqmxlJhvqZVX0ujilRwLm', 734510592, 'Active', 0, '2025-06-09 22:04:49', 'mhmdalwafi7@gmail.com', 'System Administrator', 'moh.jpg', 1, 'admin', 'Taiz - Al-Zahra', '2003-06-24', 'Taiz University', 'Management Information Systems', 'Bachelor', 'Excellent', '2021-09-10', '2025-09-10', 'Bin Laden', 'Riyadh, Saudi Arabia', 'Database Manager', '2026-07-07', '2029-04-23'),
(2, 'Anas', 'Al-Jaadi', 'anas', '$2y$10$HK16RGTrH/iMRRdjxuLPVuC0EAOXebm2hAK92F/boH/YIe.CC59qm', 77263548, 'Active', 0, '2025-06-26 13:23:52', 'anas65@gmail.com', 'Doctor', 'anas.jpg', 2, 'doctor', 'Taiz - Sana', '2022-11-02', 'Sanaa University', 'Orthopedic Medicine', 'Master', 'Excellent', '2024-05-03', '2027-03-13', 'Taiz Hospital', 'Al-Husba, Taiz, Yemen', 'Orthopedic Specialist', '2027-04-02', '2029-01-22');

-- --------------------------------------------------------
-- Indexes
-- --------------------------------------------------------
ALTER TABLE `appointments` ADD PRIMARY KEY (`appointment_id`);
ALTER TABLE `departments` ADD PRIMARY KEY (`department_id`);
ALTER TABLE `doctors` ADD PRIMARY KEY (`doctor_id`);
ALTER TABLE `doctor_ratings` ADD PRIMARY KEY (`id`);
ALTER TABLE `modules` ADD PRIMARY KEY (`module_id`), ADD UNIQUE KEY `module_name` (`module_name`);
ALTER TABLE `notifications` ADD PRIMARY KEY (`notification_id`);
ALTER TABLE `pages` ADD PRIMARY KEY (`page_id`);
ALTER TABLE `patients` ADD PRIMARY KEY (`patient_id`);
ALTER TABLE `permissions` ADD PRIMARY KEY (`permission_id`), ADD UNIQUE KEY `permission_name` (`permission_name`);
ALTER TABLE `page_role_permissions` ADD PRIMARY KEY (`permission_id`), ADD KEY `fk_prv_role` (`role_id`);
ALTER TABLE `ratings` ADD PRIMARY KEY (`rating_id`), ADD UNIQUE KEY `uk_patient_doctor` (`patient_id`,`doctor_id`), ADD KEY `fk_rating_doctor` (`doctor_id`);
ALTER TABLE `roles` ADD PRIMARY KEY (`role_id`);
ALTER TABLE `schedules` ADD PRIMARY KEY (`schedule_id`), ADD KEY `doctor_id` (`doctor_id`);
ALTER TABLE `settings` ADD PRIMARY KEY (`settings_id`);
ALTER TABLE `users` ADD PRIMARY KEY (`user_id`), ADD KEY `fk_user_role` (`role_id`);

-- --------------------------------------------------------
-- AUTO_INCREMENT
-- --------------------------------------------------------
ALTER TABLE `appointments` MODIFY `appointment_id` int(9) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=17;
ALTER TABLE `departments` MODIFY `department_id` int(9) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=18;
ALTER TABLE `doctors` MODIFY `doctor_id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=9;
ALTER TABLE `doctor_ratings` MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
ALTER TABLE `modules` MODIFY `module_id` int(11) NOT NULL AUTO_INCREMENT;
ALTER TABLE `notifications` MODIFY `notification_id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=20;
ALTER TABLE `pages` MODIFY `page_id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=13;
ALTER TABLE `patients` MODIFY `patient_id` int(9) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=9;
ALTER TABLE `permissions` MODIFY `permission_id` int(11) NOT NULL AUTO_INCREMENT;
ALTER TABLE `page_role_permissions` MODIFY `permission_id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=255;
ALTER TABLE `ratings` MODIFY `rating_id` int(11) NOT NULL AUTO_INCREMENT;
ALTER TABLE `roles` MODIFY `role_id` int(9) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=5;
ALTER TABLE `schedules` MODIFY `schedule_id` int(9) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=22;
ALTER TABLE `settings` MODIFY `settings_id` int(9) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
ALTER TABLE `users` MODIFY `user_id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=7;

-- --------------------------------------------------------
-- Foreign Keys
-- --------------------------------------------------------
ALTER TABLE `page_role_permissions`
  ADD CONSTRAINT `fk_prv_role` FOREIGN KEY (`role_id`) REFERENCES `roles` (`role_id`) ON DELETE CASCADE ON UPDATE CASCADE;

ALTER TABLE `ratings`
  ADD CONSTRAINT `fk_rating_doctor` FOREIGN KEY (`doctor_id`) REFERENCES `doctors` (`doctor_id`) ON DELETE CASCADE,
  ADD CONSTRAINT `fk_rating_patient` FOREIGN KEY (`patient_id`) REFERENCES `patients` (`patient_id`) ON DELETE CASCADE;

ALTER TABLE `users`
  ADD CONSTRAINT `fk_user_role` FOREIGN KEY (`role_id`) REFERENCES `roles` (`role_id`) ON DELETE SET NULL ON UPDATE CASCADE;

COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
