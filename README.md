Node.js + Express 
// vendorController.js
const express = require('express');
const router = express.Router();

router.get('/vendors', (req, res) => {
  res.json({ message: 'Get all vendors' });
});

router.post('/vendors', (req, res) => {
  res.json({ message: '


  // server.js
const express = require('express');
const app = express();
const vendorRoutes = require('./vendorController');

app.use('/api', vendorRoutes);

app.listen(3000, () => console.log('Server running on port 3000'));


