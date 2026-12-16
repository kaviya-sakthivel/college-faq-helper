       FIGURE 8 – WHAT HAPPENS ON ASK?

                 USER
                   |
                   v
          Types a question
                   |
                   v
             ASK BUTTON
                   |
                   v
          HTML FORM (POST)
                   |
                   v
           FLASK SERVER
                   |
                   v
      Reads the question using
      request.form.get("question")
                   |
                   v
         HTML PAGE RESPONSE
                   |
                   v
        GREEN REPLY BOX
         Displays question