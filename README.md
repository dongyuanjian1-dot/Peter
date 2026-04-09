import lego from './lego.jpg';
import './index.css';

function index() {
  return (
    <div className="index">
      <header className="index-header">
        <img src={lego} className="index-lego" alt="lego" />
        <h1>Welcome to my website about lego.</h1>
        <p>This is my own project.</p>
        <a
          className="-link"
          href="http://192.168.56.1:3002"
          target="_blank"
          rel="noopener noreferrer"
        >
        Visit my website
        </a>
      </header>
    </div>
  );
  <footer>
    <p>Yuanjian Dong s397151@students.cdu.edu.au</p>
  </footer>
}

export default Mywebsite;


.index {
  text-align: center;
}

.index-lego {
  height: 30px;
  pointer-events: none;
}

@media (prefers-reduced-motion: no-preference) {
  .index-lego {
    animation: index-lego-spin infinite 20s linear;
  }
}

.index-header {
  background-color:blueviolet;
  min-height: 100px;
  display: flex;
  flex-direction: column;
  align-items: center;
  width:150ox;
  justify-content: center;
  font-size: calc(10px + 2vmin);
  color: white;
}

.index-footer {
  background-color:blueviolet;
  min-height: 100px;
  display: flex;
  flex-direction: column;
  align-items: center;
  width:150ox;
  justify-content: center;
  font-size: calc(10px + 2vmin);
  color: white;
}
.index-link {
  color:aquamarine;
}

@keyframes index-lego-spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
