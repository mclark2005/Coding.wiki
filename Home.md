Need to get coding to work  and send email alert or auto share file it creates





/**
 * Creates a Google Slides and sends an email to the current user with a link to the doc.
 */
function createAndSendDocument() {
  // Create a new Google Slides named 'Insert art here'
  var slides= SlidesApp.create('Insert art here');
  // share Goggle Slides named Insert art here with mc176232@mypacyber.org

  // Get the URL of the document.
  var url = slides.getUrl();

  // Get the email address of the active user - that's you.
  var email = Session.getActiveUser().getEmail();

  // Get the name of the document to use as an email subject line.
  var subject = slides.getName();

  // Append a new string to the "url" variable to use as an email body.
  var body = 'Link to your presentation: ' + url;

  // Send yourself an email with a link to the document.
  GmailApp.sendEmail(email, subject, body);