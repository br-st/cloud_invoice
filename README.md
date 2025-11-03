# cloud_invoice
Invoice 


📂 File Structure Overview
Just to confirm, your final file structure on the server should look like this:

/your-app-directory/
│
├── .htaccess
├── .htpasswd
├── index.php
├── style.css
│
└── /uploads/
    └── (logos will be stored here)
You must manually create the /uploads/ directory and ensure your PHP script has permission to write to it.

## 1. Database Setup (SQL)
Here is a single, consolidated SQL script that includes all the tables and new fields we've added. You can run this one script to set up a new, complete database.

SQL

--
-- Table structure for `settings`
--
CREATE TABLE `settings` (
  `setting_key` varchar(50) NOT NULL PRIMARY KEY,
  `setting_value` text NOT NULL
);

--
-- Table structure for `invoices`
--
CREATE TABLE `invoices` (
  `id` int(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `invoice_number` varchar(50) NOT NULL,
  `client_name` varchar(255) NOT NULL,
  `title` varchar(255) NOT NULL,
  `details` text,
  `issue_date` date NOT NULL,
  `due_date` date NOT NULL,
  `status` enum('unpaid','paid') NOT NULL DEFAULT 'unpaid',
  `reference` varchar(255) DEFAULT NULL,
  `payment_terms` text DEFAULT NULL,
  `banking_info` text DEFAULT NULL,
  UNIQUE KEY `invoice_number` (`invoice_number`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Table structure for `invoice_items`
--
CREATE TABLE `invoice_items` (
  `id` int(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `invoice_id` int(11) NOT NULL,
  `item_type` enum('service','expense') NOT NULL,
  `description` varchar(255) NOT NULL,
  `quantity` decimal(10,2) NOT NULL,
  `cost` decimal(10,2) NOT NULL,
  `taxable` tinyint(1) NOT NULL DEFAULT 1,
  KEY `invoice_id` (`invoice_id`),
  CONSTRAINT `invoice_items_ibfk_1` FOREIGN KEY (`invoice_id`) REFERENCES `invoices` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Default Settings Data
--
REPLACE INTO `settings` (`setting_key`, `setting_value`) VALUES
('color_bg', '#000000'),
('color_boxes', '#222222'),
('color_text', '#f0f0f0'),
('color_text_muted', '#888888'),
('currency', 'JPY'),
('default_banking_info', 'Bank Name:\nAccount #: 123456\nSWIFT: BANKNAMEJP'),
('default_payment_terms', 'Payment is due upon receipt.'),
('font_family', 'Roboto'),
('invoice_prefix', 'INV-'),
('logo_path', ''),
('primary_color', '#8e44ad'),
('user_address', '123 Main Street\nYourtown, ST 12345'),
('user_name', 'Your Company Name');

## 2. Security Setup
This process involves creating two files: .htaccess and .htpasswd.

### Step 1: Create the .htaccess File
Create a file named .htaccess in the same directory as your index.php file. Copy and paste the code below into it.

Apache

# 1. Password Protect the App
<Files "index.php">
    AuthType Basic
    AuthName "Invoice App Login"
    
    # IMPORTANT: Update this to the full server path of your .htpasswd file
    AuthUserFile "/var/www/html/invoices/.htpasswd"
    
    Require valid-user
</Files>

# 2. (Optional) Block Bots
# This section can cause a 500 Internal Server Error if mod_rewrite
# is not enabled on your server. If you get an error, delete these 3 lines.
RewriteEngine On
RewriteCond %{HTTP_USER_AGENT} (googlebot|bingbot|Baiduspider|MJ12bot|AhrefsBot|slurp|duckduckbot|YandexBot) [NC]
RewriteRule .* - [F,L]
How to find your AuthUserFile path: The most common error is getting this path wrong. To find the correct path:

Create a temporary file named path.php in the same directory.

Put this one line of code in it: <?php echo __DIR__; ?>

Visit your-domain.com/your-app-directory/path.php in a browser.

It will display the full server path, like /home/dh_twif8u/app.br-st.com/cloudinvoice.

Use this path in the AuthUserFile line and add /.htpasswd to the end.

Delete path.php immediately.

### Step 2: Create the .htpasswd File
This file stores your encrypted password. You cannot create it by hand.

Method 1: Command Line (Your successful method)
Log in to your server's command line.

Navigate to your home directory (which is always writable) by typing:

Bash

cd ~
Create the password file. Replace admin with your desired username.

Bash

htpasswd -c .htpasswd admin
It will ask you to type and re-type a password.

Now, move the file into your app directory. (Use the path you found in Step 1).

Bash

mv .htpasswd /home/dh_twif8u/app.br-st.com/cloudinvoice/
Method 2: Online Generator (If you lose command line access)
Go to an online .htpasswd generator.

Enter your desired username and password.

It will generate a line of text, like admin:$apr1$jI9.x2/...

Open a plain text editor (like Notepad or TextEdit in "Plain Text" mode).

Paste that single line of text into the file.

Save the file. When saving, set the file type to "All Files" and name it exactly .htpasswd (with the dot and no .txt extension).

Upload this file to your app directory.
