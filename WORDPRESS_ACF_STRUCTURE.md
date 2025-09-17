# Project Ascend: WordPress ACF Data Structure (v1.0)

This document serves as the blueprint for the Headless WordPress backend configuration. It defines the Custom Post Types (CPTs) and the associated custom fields (using Advanced Custom Fields - ACF) required to power the new `kihlstroms.se` Next.js frontend.

---

## 1. CPT: Vehicle (post_type: `vehicle`)

This is the core post type for all new and used professional vehicles.

### Fields:

**General Information:**
*   `vehicle_title` (Standard Post Title)
*   `vehicle_description` (Standard Post Content/WYSIWYG)
*   `vehicle_short_description` (Type: Text Area) - A brief summary for list views.
*   `vehicle_status` (Type: Taxonomy `status`) - Terms: New, Used, On Order.
*   `vehicle_brand` (Type: Taxonomy `brand`) - Terms: IVECO, Isuzu.
*   `vehicle_model` (Type: Text) - e.g., "Daily", "D-Max".
*   `vehicle_year` (Type: Number)
*   `vehicle_mileage` (Type: Number) - Conditional: show if `vehicle_status` is "Used".

**Pricing & Purchase:**
*   `vehicle_price` (Type: Number) - Price excluding VAT.
*   `vehicle_leasing_price` (Type: Number) - Example monthly leasing cost.
*   `vehicle_is_campaign` (Type: True/False) - To flag vehicles with active campaigns.
*   `vehicle_related_campaign` (Type: Relationship) - Link to the 'Campaign' CPT if applicable.

**Media:**
*   `vehicle_main_image` (Type: Image) - The primary hero image.
*   `vehicle_gallery` (Type: Gallery) - Additional images of the vehicle.

**Technical Specifications (Fields within a Field Group):**
*   `spec_engine` (Type: Text)
*   `spec_power_hp` (Type: Number) - Horsepower.
*   `spec_fuel_type` (Type: Taxonomy `fuel_type`) - Terms: Diesel, HVO100, Biogas, Electric.
*   `spec_transmission` (Type: Select) - Options: Automatic, Manual.
*   `spec_drive_type` (Type: Select) - Options: 4x2, 4x4, etc.
*   `spec_load_capacity_kg` (Type: Number)
*   `spec_load_volume_m3` (Type: Number)
*   `spec_chassis_type` (Type: Text) - e.g., "Skåp", "Flak", "Chassi".

**Data for TCO Calculator:**
*   `tco_fuel_consumption` (Type: Number) - L/100km or kWh/100km.
*   `tco_service_interval_km` (Type: Number)
*   `tco_vehicle_tax_yearly` (Type: Number)
*   `tco_estimated_resale_value_3yr` (Type: Number) - Estimated value after 3 years.
*   `tco_estimated_resale_value_5yr` (Type: Number) - Estimated value after 5 years.

---

## 2. CPT: Campaign (post_type: `campaign`)

For managing sales promotions and offers.

### Fields:

*   `campaign_title` (Standard Post Title)
*   `campaign_description` (Standard Post Content/WYSIWYG)
*   `campaign_featured_image` (Type: Image)
*   `campaign_start_date` (Type: Date Picker)
*   `campaign_end_date` (Type: Date Picker)
*   `campaign_discount_type` (Type: Select) - Options: "Percentage Off", "Fixed Amount Off", "Special Price".
*   `campaign_discount_value` (Type: Number)

---

## 3. CPT: Trade-In Request (post_type: `trade_in_request`)

To store submissions from the "Kihlströms Trade-In" form. This provides a record and allows for easy management.

### Fields:

*   `request_contact_name` (Type: Text)
*   `request_contact_email` (Type: Email)
*   `request_contact_phone` (Type: Text)
*   `request_reg_number` (Type: Text)
*   `request_vehicle_model` (Type: Text)
*   `request_vehicle_year` (Type: Number)
*   `request_vehicle_mileage` (Type: Number)
*   `request_condition_notes` (Type: Text Area)
*   `request_photos` (Type: Gallery)
*   `request_status` (Type: Select) - Options: New, Contacted, Inspected, Offer Made, Closed.
*   `request_estimated_value` (Type: Number) - To be filled in by Kihlströms staff.

---

## 4. CPT: Location (post_type: `location`)

To manage Kihlströms' physical locations.

### Fields:

*   `location_name` (Standard Post Title) - e.g., "Kihlströms Stockholm Syd (Smista)".
*   `location_address` (Type: Google Map or Text Area)
*   `location_phone` (Type: Text)
*   `location_email` (Type: Email)
*   `location_opening_hours` (Type: Repeater)
    *   `day` (Type: Select) - Options: Monday, Tuesday, etc.
    *   `hours` (Type: Text) - e.g., "07:00 - 17:00".
*   `location_services` (Type: Taxonomy `services`) - Terms: Vehicle Sales, Workshop, Parts.
