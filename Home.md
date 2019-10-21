Welcome to the Enventory wiki!<br><br>
change style look java<br>
try {<br>
   UIManager.setLookAndFeel("com.sun.java.swing.plaf.windows.WindowsLookAndFeel");<br>
} catch (ClassNotFoundException ex) {<br>
                    Logger.getLogger(program.class.getName()).log(Level.SEVERE, null, ex);<br>
                } catch (InstantiationException ex) {<br>
                    Logger.getLogger(program.class.getName()).log(Level.SEVERE, null, ex);<br>
                } catch (IllegalAccessException ex) {<br>
                    Logger.getLogger(program.class.getName()).log(Level.SEVERE, null, ex);<br>
                } catch (UnsupportedLookAndFeelException ex) {<br>
                    Logger.getLogger(program.class.getName()).log(Level.SEVERE, null, ex);<br>
                }<br>