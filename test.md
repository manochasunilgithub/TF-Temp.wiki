"dependencies": {
    "express": "^4.16.4",
    "socket.io": "^2.2.0",
    "zmq": "^2.15.3"
  }

new directory in server folder called routes
// index.js
const express = require("express");
const router = express.Router();
router.get("/", (req, res) => {
  res.send({ response: "This is web socket app, running.. so connect via socket client" }).status(200);
});
module.exports = router;