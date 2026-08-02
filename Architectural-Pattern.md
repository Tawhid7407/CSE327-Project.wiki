<html>
<body>
<!--StartFragment--><html><head></head><body><h1>01 · Architectural Pattern — MVT</h1>
<p>MediConnect is built with Django, which follows <strong>MVT (Model–View–Template)</strong> — a variant of the classic MVC pattern with three components instead of four named parts.</p>
<hr>

Model |   | View |   | Template
-- | -- | -- | -- | --
accounts/models.py<br>doctors/models.py<br>appointments/models.py<br>prescriptions/models.py<br>+ 6 more apps | ⇄<br>ORM query / save | appointments/views.py<br>doctors/views.py<br>accounts/decorators.py<br>mediconnect/urls.py | →<br>context dict | templates/patient/*.html<br>templates/doctor/*.html<br>templates/admin_panel/*.html


<hr>
<h1>01a · Example Request Flow — Booking an Appointment</h1>
<p><em>Tracing one real user action through all three layers, end to end.</em></p>
<ol>
<li><strong>Browser → View.</strong> Patient submits the booking form on <code>patient/doctor_detail.html</code>, POSTing to <code>appointments/book/&lt;doctor_id&gt;/</code>.</li>
<li><strong>View → Model (write).</strong> <code>appointments/views.py → book_appointment()</code> validates the data with <code>AppointmentForm</code>, then creates a row via <code>Appointment.objects</code>.</li>
<li><strong>Model → View (side effect).</strong> The view calls <code>notifications/utils.py → create_notification()</code>, which writes a new <code>Notification</code> row for the doctor.</li>
<li><strong>View → Template.</strong> The view redirects to <code>appointments:my_appointments</code>, which re-queries the Model and renders <code>patient/my_appointments.html</code> with the updated list.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>