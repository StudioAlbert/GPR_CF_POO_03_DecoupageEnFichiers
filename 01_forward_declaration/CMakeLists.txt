add_executable(01_forward_declaration
        main.cc
        src/arme.cc
        src/joueur.cc)
target_include_directories(01_forward_declaration PRIVATE include)
