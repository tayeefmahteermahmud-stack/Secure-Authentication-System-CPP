# Secure-Authentication-System(C++)
A C++ based Secure Authentication System with User Registration, Login and Password Validation.
#include <bits/stdc++.h>
using namespace std;
class Authentication{
    public:
        string username;
        string email;
        string entpassword;
        string conpassword;
        Authentication(){

        }
        Authentication(string un , string el , string ep , string cp) {
            username = un;
            email = el;
            entpassword = ep;
            conpassword = cp;
        }
};
int main(){
    int choice , sichoice , aichoice , apchoice , size , sdchoice;
    int pspchoice , sign , k;
    int flag = 0;
    int length = 0;
    int special_character = 0;
    int uppercase_letters = 0;
    int lowercase_letters = 0;
    int digits = 0;
    Authentication Account;
    string Email , Username , Entpassword , Conpassword , LoginPassword , LoginUsername , copy;
    while(1){
        cout << "===============================================================" << endl;
        cout << "\t\t SECURE AUTHENTICATION SYSTEM" << endl;
        cout << "===============================================================\n" << endl;
        cout << "\t\tWelcome to Secure Access Portal\n" << endl;
        cout << "\t\t1. Create New Account\n";
        cout << "\t\t2. Login\n";
        cout << "\t\t3. Security Information" << endl;
        cout << "\t\t4. Exit\n" << endl;
        cout << "---------------------------------------------------------------\n" << endl;
        cout << "Enter your choice: ";
        cin >> choice;
        cout << "\n===============================================================\n" << endl;
        switch(choice){
            case 1:
                cout << "\n=================== USER REGISTRATION =================\n";
                cin.ignore();
                cout << "\nEnter Username: ";
                getline(cin,Username);
                while(Username == ""){
                    cout << "\nUsername cannot be empty!\n" << endl;
                    cout << "Enter a valid Username: ";
                    getline(cin,Username);
                }
                cout << "Enter Email: ";
                getline(cin,Email);
                while(true){
                    size = Email.size();
                    if(Email.empty()){
                        cout << "\nEmail cannot be empty!\n" << endl;
                    }
                    else{
                        copy = "";
                        if(size > 10){
                            copy = Email.substr(size-10);
                        }
                        sign = 0;
                        for(k = 0 ; k < size -10 ; k++){
                            if(isupper((unsigned char)Email[k])){
                                sign = 1;
                                break;
                            }
                        }
                        if((copy == "@gmail.com" || copy == "@yahoo.com") && sign == 0 && size > 10){
                        break;
                        }
                        cout << "\nEnter a valid email address!\n" << endl;
                    }
                    cout << "Enter a valid email address: ";
                    getline(cin,Email);
                }
                cout << "Enter Password: ";
                getline(cin,Entpassword);
                length = Entpassword.size();
                for(int i = 0 ; i < length ; i++){
                    if(Entpassword[i] >= 'A' && Entpassword[i] <= 'Z'){
                        uppercase_letters++;
                    }
                    else if(Entpassword[i] >= 'a' && Entpassword[i] <= 'z'){
                        lowercase_letters++;
                    }
                    else if(Entpassword[i] >= '0' && Entpassword[i] <= '9'){
                        digits++;
                    }
                    else{
                        special_character++;
                    }
                }
                while(uppercase_letters == 0 || lowercase_letters == 0 || special_character == 0 || digits == 0 || length < 8){
                    cout << "\nWeak Password!" << endl;
                    cout << "Please choose a stronger password." << endl;
                    cout << "\nPassword must contain at least:" << endl;
                    cout << "1. One Uppercase Letter (A-Z)" << endl;
                    cout << "2. One Lowercase Letter (a-z)" << endl;
                    cout << "3. One Digit (0-9)" << endl;
                    cout << "4. One Special Character (@, #, $, etc.)" << endl;
                    cout << "5. Minimum 8 Characters in Length" << endl;
                    cout << "\nEnter Password: ";
                    getline(cin,Entpassword);
                    uppercase_letters = lowercase_letters = digits = length = special_character = 0;
                    length = Entpassword.length();
                    for(int i = 0 ; i < length ; i++){
                        if(Entpassword[i] >= 'A' && Entpassword[i] <= 'Z'){
                            uppercase_letters++;
                        }
                        else if(Entpassword[i] >= 'a' && Entpassword[i] <= 'z'){
                            lowercase_letters++;
                        }
                        else if(Entpassword[i] >= '0' && Entpassword[i] <= '9'){
                            digits++;
                        }
                        else{
                            special_character++;
                        }
                    }
                }
                cout << "Confirm Password: ";
                getline(cin,Conpassword);
                while(Entpassword != Conpassword){
                    cout << "\nPassword and confirm password do not match!" << endl;
                    cout << "Please enter the same password in both fields.\n" << endl;
                    cout << "Enter Password: ";
                    getline(cin,Entpassword);
                    cout << "Confirm Password: ";
                    getline(cin,Conpassword);
                    uppercase_letters = lowercase_letters = digits = length = 0;
                    for(int i = 0 ; i < length ; i++){
                        if(Entpassword[i] >= 'A' && Entpassword[i] <= 'Z'){
                            uppercase_letters++;
                        }
                        else if(Entpassword[i] >= 'a' && Entpassword[i] <= 'z'){
                            lowercase_letters++;
                        }
                        else if(Entpassword[i] >= '0' && Entpassword[i] <= '9'){
                            digits++;
                        }
                        else{
                            special_character++;
                        }
                    }
                    while(uppercase_letters == 0 || lowercase_letters == 0 || special_character == 0 || digits == 0 || length < 8){
                        cout << "\nWeak Password!" << endl;
                        cout << "Please choose a stronger password." << endl;
                        cout << "\nPassword must contain at least:" << endl;
                        cout << "1. One Uppercase Letter (A-Z)" << endl;
                        cout << "2. One Lowercase Letter (a-z)" << endl;
                        cout << "3. One Digit (0-9)" << endl;
                        cout << "4. One Special Character (@, #, $, etc.)" << endl;
                        cout << "5. Minimum 8 Characters in Length" << endl;
                        cout << "\nEnter Password: ";
                        getline(cin,Entpassword);
                        uppercase_letters = lowercase_letters = digits = length = 0;
                        length = Entpassword.length();
                        for(int i = 0 ; i < length ; i++){
                            if(Entpassword[i] >= 'A' && Entpassword[i] <= 'Z'){
                                uppercase_letters++;
                            }
                            else if(Entpassword[i] >= 'a' && Entpassword[i] <= 'z'){
                                lowercase_letters++;
                            }
                            else if(Entpassword[i] >= '0' && Entpassword[i] <= '9'){
                                digits++;
                            }
                            else{
                                special_character++;
                            }
                        }
                    }
                }
                Account = Authentication(Username , Email , Entpassword , Conpassword);
                cout << "\nChecking Password Security...\n" << endl;
                cout << "Account Registration Successfull!\n" << endl;
                cout << "Your Account has been created.\n" << endl;
                break;
            case 2:
                cout << "====================== USER LOGIN =====================\n" << endl;
                cout << "Enter Username: ";
                cin >> LoginUsername;
                cout << "Enter Password: ";
                cin >> LoginPassword;
                cout << "\nAuthenticating User...\n" << endl;
                if(Conpassword == LoginPassword){
                    cout << "Access Granted!\n";
                    cout << "Welcome to Secure Dashboard\n" << endl;
                    cout << "==================== SECURE DASHBOARD ===================\n" << endl;
                    cout << "\nWelcome, " << Username;
                    cout << "\n";
                    cout << "1. View Account Information\n";
                    cout << "2. Change Password" << endl;
                    cout << "3. View Login History" << endl;
                    cout << "4. Security Status" << endl;
                    cout << "5. Logout" << endl;
                    cout << "\nEnter your choice: ";
                    cin >> sdchoice;
                }
                else{
                    cout << "\nIncorrect Password!\nPlease Try Again.\n" << endl;
                }
                break;
            case 3:
                cout << "================== SECURITY INFORMATION ================\n" << endl;
                cout << "1. Password Security Policy" << endl;
                cout << "2. Account Protection" << endl;
                cout << "3. Authentication Information" << endl;
                cout << "4. Back to Main Menu" << endl;
                cout << "\nEnter your choice: ";
                cin >> sichoice;
                cout << "\n";
                switch(sichoice){
                    case 1:
                        cout << "================ PASSWORD SECURITY POLICY ===============\n" << endl;
                        cout << "1. Minimum 8 Characters." << endl;
                        cout << "2. Use Letters and Numbers." << endl;
                        cout << "3. Use Special Characters" << endl;
                        cout << "4. Avoid Common Passwords\n" << endl;
                        cout << "\nEnter your choice: ";
                        cin >> pspchoice;
                        switch(pspchoice){
                            case 1:
                                cout << "\n================= MINIMUM 8 CHARACTERS ================\n" << endl;
                                cout << "Your password must contain at least 8 characters." << endl;
                                cout << "Longer passwords can provide better security.\n" << endl;
                                cout << "---------------------------------------------------------\n" << endl;
                                break;
                            case 2:
                                cout << "\n================= USE LETTERS AND NUMBERS ================\n" << endl;
                                cout << "Your password should contain both letters and numbers." << endl;
                                cout << "This helps make your password strongger.\n" << endl;
                                cout << "---------------------------------------------------------\n" << endl;
                                break;
                            case 3:
                                cout << "\n================= USE SPECIAL CHARACTERS =================\n" << endl;
                                cout << "Your password should contain special characters such as @, #, $, & or %" << endl;
                                cout << "This helps improve password security.\n" << endl;
                                cout << "---------------------------------------------------------\n" << endl;
                                break;
                            case 4:
                                cout << "\n================ AVOID COMMON PASSWORDS =================\n" << endl;
                                cout << "Avoid using common passwords such as 12345678 or password" << endl;
                                cout << "Choose a unique password to protect your account.\n" << endl;
                                cout << "---------------------------------------------------------\n" << endl;
                                break;
                            default:
                                cout << "\nInvalid Choice!\n" << endl;
                                cout << "Please Select a valid option.\n" << endl;
                                cout << "Try Again.\n" << endl;
                                continue;
                        }
                        break;
                    case 2:
                        cout << "==================== ACCOUNT PROTECTION ==================\n" << endl;
                        cout << "1. Password Protection" << endl;
                        cout << "2. Wrong Login Attempt Detection" << endl;
                        cout << "3. Account Locking" << endl;
                        cout << "4. Personal Data Protection" << endl;
                        cout << "\nEnter your choice: ";
                        cin >> apchoice;
                        switch(apchoice){
                            case 1:
                                cout << "\n=================== PASSWORD PROTECTION =================\n" << endl;
                                cout << "A strong password helps protect your account. \n" << endl;
                                cout << "Never share your password with anyone. \n" << endl;
                                cout << "---------------------------------------------------------\n" << endl;
                                break;
                            case 2:
                                cout << "\n======== WRONG LOGIN ATTEMPT DETECTION PROTECTION =======\n" << endl;
                                cout << "A system monitors failed login attempts. \n" << endl;
                                cout << "Repeated incorrect passwords may trigger security protection. \n" << endl;
                                cout << "---------------------------------------------------------\n" << endl;
                                break;
                            case 3:
                                cout << "\n===================== ACCOUNT LOCKING ===================\n" << endl;
                                cout << "The system may temporarily lock an account after several failed attempts.\n" << endl;
                                cout << "This helps prevent unauthorized access. \n" << endl;
                                cout << "---------------------------------------------------------\n" << endl;
                                break;
                            case 4:
                                cout << "\n================ PERSONAL DATA PROTECTION ===============\n" << endl;
                                cout << "Keep your personal information private. \n" << endl;
                                cout << "The system should protect sensitive user information from unauthorized access. \n" << endl;
                                cout << "---------------------------------------------------------\n" << endl;
                                break;
                            default:
                                cout << "\nInvalid Choice!\n" << endl;
                                cout << "Please Select a valid option.\n" << endl;
                                cout << "Try Again.\n" << endl;
                                continue;
                        }
                        break;
                    case 3:
                        cout << "\n================ AUTHENTICATION INFORMATION ==============\n" << endl;
                        cout << "1. What is login?" << endl;
                        cout << "2. Why Username is Needed?" << endl;
                        cout << "3. Why Password is Needed?" << endl;
                        cout << "4. How Login Works?" << endl;
                        cout << "\nEnter your choice: ";
                        cin >> aichoice;
                        cout << "\n";
                        switch(aichoice){
                            case 1:
                                cout << "\n=================== WHAT IS LOGIN? =================\n" << endl;
                                cout << "Login is the process of accessing an account using a valid username and password.\n" << endl;
                                cout << "It helps the system identify the user." << endl;
                                cout << "\n----------------------------------------------------\n" << endl;
                                break;
                            case 2:
                                cout << "================ WHY USERNAME IS NEEDED? ==============\n" << endl;
                                cout << "A username helps identify a specific user in the system.\n" << endl;
                                cout << "Each user should have a unique username." << endl;
                                cout << "\n ---------------------------------------------------\n" << endl;
                                break;
                            case 3:
                                cout << "\n================ WHY PASSWORD IS NEEDED? ==============\n" << endl;
                                cout << "A password helps protect an account.\n" << endl;
                                cout << "Only users with valid login credentials should be allowed to access the account." << endl;
                                cout << "\n ---------------------------------------------------\n" << endl;
                                break;
                            case 4:
                                cout << "\n================ HOW LOGIN WORKS? ==============\n" << endl;
                                cout << "1. User enters Username." << endl;
                                cout << "2. Users enters Password." << endl;
                                cout << "3. System verifies the information." << endl;
                                cout << "4. Access is granted if the information is valid." << endl;
                                cout << "\n ---------------------------------------------------\n" << endl;
                                break;
                            default:
                                cout << "\nInvalid Choice!\n" << endl;
                                cout << "Please Select a valid option.\n" << endl;
                                cout << "Try Again.\n" << endl;
                                continue;
                        }
                        break;
                    case 4:
                        break;
                    default:
                        cout << "Invalid Choice!\n" << endl;
                        cout << "Please select a valid option.\n" << endl;
                        cout << "Try Again.\n" << endl;
                        break;
                }
                break;
            case 4:
                flag = 1;
                break;
            default:
                flag = 2;
                break;
        }
        if(flag == 1){
            cout << "===============================================================" << endl;
            cout << "\t\t SECURE AUTHENTICATION SYSTEM" << endl;
            cout << "===============================================================\n" << endl;
            cout << "\n\t\tThank you for using our system!" << endl;
            cout << "\n\t\t\tExiting Program...\n" << endl;
            cout << "===============================================================\n" << endl;
            break;
        }
        else if(flag == 2){
            cout << "Invalid Choice!\n" << endl;
            cout << "Please select a valid option.\n" << endl;
            cout << "Try Again.\n" << endl;
        }
    }
    return 0;
}
