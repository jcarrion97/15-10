# 15-10

/* ============================
       SEMANA 09 - Flexbox y Grid Layout
       ============================ */
    .galeria {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      width: 80%;
      margin: auto;
    }

    .galeria img {
      width: 100%;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.2);
      transition: transform 0.3s;
    }

    .galeria img:hover {
      transform: scale(1.05);
    }

    footer {
      text-align: center;
      background-color: #e63946;
      color: white;
      padding: 15px;
      margin-top: 40px;
    }
  </style>
</head>
