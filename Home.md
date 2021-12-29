Welcome to the tcc-source-c wiki!

Пример, настройки плугина Npp-Exec для notepad++

```
echo > Setup required Environment
echo -------------------------------------
ENV_SET PATH=C:\tcc 
cd $(CURRENT_DIRECTORY)
echo > Saving Current File
echo -------------------------
npp_save
echo
echo > run program
echo -----------------------
cmd /c tcc -vvv -lglfw -lopengl32 -lglu32 -DGLFW_DLL -run $(FILE_NAME)
echo
echo > Reset Environment
echo --------------------------
ENV_UNSET PATH
```





