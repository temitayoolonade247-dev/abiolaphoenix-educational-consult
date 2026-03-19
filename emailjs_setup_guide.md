# EmailJS Setup Guide for Abiola Phoenix Inquiry Form

This guide will help you set up Gmail integration for your inquiry form so that all submissions are sent to your email.

## Step 1: Create EmailJS Account

1. Visit [https://www.emailjs.com/](https://www.emailjs.com/)
2. Click **Sign Up** (top right)
3. Create a free account using your email
4. Verify your email address
5. Log in to your EmailJS dashboard

## Step 2: Connect Gmail to EmailJS

1. In the EmailJS dashboard, click on **Email Services** (left sidebar)
2. Click **Add New Service**
3. Select **Gmail** from the list
4. Click **Connect with Gmail**
5. You'll be redirected to authorize EmailJS to access your Gmail
6. Click **Allow** when prompted
7. Once connected, you'll see your service details
8. **COPY and SAVE your Service ID** (looks like: `service_xxxxxxxxxxxxx`)

## Step 3: Create Email Template

1. In the EmailJS dashboard, click on **Email Templates** (left sidebar)
2. Click **Create New Template**
3. Use these settings:

**Template Settings:**
- **From Email:** `{{from_email}}`
- **To Email:** `abiolaphoenixeduconsult@gmail.com` (your Gmail)
- **Subject:** `New Inquiry from {{from_name}}`

**Template Content (Email Body):**

```
NEW INQUIRY RECEIVED

================================
PERSONAL INFORMATION
================================
Name: {{from_name}}
Email: {{from_email}}
Phone: {{phone}}

================================
ACADEMIC INFORMATION
================================
Institution: {{institution}}
Program: {{program}}
Academic Level: {{academicLevel}}

================================
SERVICES INTERESTED IN
================================
{{services}}

================================
PROJECT DETAILS
================================
Title: {{projectTitle}}

Description:
{{projectDescription}}

Research Type: {{researchType}}
Expected Start Date: {{startDate}}
Deadline: {{deadline}}

================================
TOOLS & TECHNOLOGIES
================================
{{tools}}

================================
COMMUNICATION PREFERENCES
================================
Preferred Contact Method: {{contactMethod}}
Best Time to Contact: {{callTime}}

================================
TIMELINE & BUDGET
================================
Urgency: {{urgency}}
Budget Range: {{budget}}

================================
ADDITIONAL INFORMATION
================================
{{additionalInfo}}

Newsletter Signup: {{newsletter}}

================================
This inquiry was submitted via your website form.
```

4. Click **Save Template**
5. You'll see a preview - this is your template
6. **COPY and SAVE your Template ID** (looks like: `template_xxxxxxxxxxxxx`)

## Step 4: Get Your Public Key

1. In the EmailJS dashboard, click **Account** (top right profile icon)
2. Click **API Keys**
3. Look for **Public Key**
4. **COPY and SAVE it** (looks like: `xxxxxxxxxxxxxxxxxxx`)

## Step 5: Update Your Form

Now that you have all three credentials, provide them to the developer, or update the form.html file yourself:

Find this section in `form.html` (around line 848):
```javascript
emailjs.init("YOUR_PUBLIC_KEY");
...
emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", {
    to_email: "YOUR_GMAIL@gmail.com",
```

Replace:
- `YOUR_PUBLIC_KEY` → Your EmailJS Public Key
- `YOUR_SERVICE_ID` → Your EmailJS Service ID
- `YOUR_TEMPLATE_ID` → Your EmailJS Template ID  
- `YOUR_GMAIL@gmail.com` → abiolaphoenixeduconsult@gmail.com

## Step 6: Test Your Form

1. Go to your website
2. Fill out the inquiry form completely
3. Click "Submit Inquiry"
4. Check your Gmail inbox for the inquiry submission

## Troubleshooting

**Issue: "Invalid Service/Template/Public Key" error**
- Double-check that you copied the keys correctly without extra spaces
- Make sure you're using the right credentials (Public Key, not Private Key)

**Issue: Form submits but email doesn't arrive**
- Check your spam folder
- Verify the Gmail address is spelled correctly in the form code
- Check EmailJS dashboard for delivery status

**Issue: Getting CORS errors**
- Make sure you're using your **Public Key**, not Private Key
- Public key is safe to expose in client-side code

## Security Note

The Public Key in the form.html file is safe to be public (hence the name). The Private Key should NEVER be shared or included in client-side code.

## Need Help?

EmailJS Support: https://www.emailjs.com/docs/
Contact Abiola Phoenix: abiolaphoenixeduconsult@gmail.com
