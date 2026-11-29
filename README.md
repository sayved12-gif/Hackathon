#include <stdio.h>
#include <string.h>

struct Account
{
    int accno;
    char name[30];
    int pin;
    float balance;
};

void menu();
void checkBalance(struct Account *a);
void deposit(struct Account *a);
void withdraw(struct Account *a);
void transfer(struct Account *a);
void changePin(struct Account *a);
void history();
void addHistory(char msg[]);

int main()
{
    struct Account a = {1001, "Vedansh Vyas", 1234, 10000};

    int enteredPin;
    int choice;
    int attempts = 3;

    printf("\n----- ATM SIMULATION -----\n");

    // checking pin
    while(attempts > 0)
    {
        printf("Enter PIN: ");
        scanf("%d", &enteredPin);

        if(enteredPin == a.pin)
        {
            printf("\nLogin successful\n");
            break;
        }
        else
        {
            attempts--;
            printf("Wrong PIN\n");

            if(attempts > 0)
                printf("%d attempts left\n", attempts);
        }
    }

    if(attempts == 0)
    {
        printf("Too many wrong attempts\n");
        return 0;
    }

    do
    {
        menu();

        printf("Enter choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                checkBalance(&a);
                break;

            case 2:
                deposit(&a);
                break;

            case 3:
                withdraw(&a);
                break;

            case 4:
                transfer(&a);
                break;

            case 5:
                changePin(&a);
                break;

            case 6:
                history();
                break;

            case 7:
                printf("\nThank you for using the ATM\n");
                break;

            default:
                printf("\nInvalid choice\n");
        }

    } while(choice != 7);

    return 0;
}


void menu()
{
    printf("\n\n------ ATM MENU ------\n");
    printf("1. Check Balance\n");
    printf("2. Deposit Money\n");
    printf("3. Withdraw Money\n");
    printf("4. Transfer Money\n");
    printf("5. Change PIN\n");
    printf("6. Transaction History\n");
    printf("7. Exit\n");
}


void checkBalance(struct Account *a)
{
    printf("\nAccount Holder: %s\n", a->name);
    printf("Account Number: %d\n", a->accno);
    printf("Current Balance: Rs. %.2f\n", a->balance);
}


void deposit(struct Account *a)
{
    float amount;
    char msg[100];

    printf("Enter amount to deposit: ");
    scanf("%f", &amount);

    if(amount <= 0)
    {
        printf("Invalid amount\n");
        return;
    }

    a->balance = a->balance + amount;

    printf("Money deposited successfully\n");
    printf("New balance: Rs. %.2f\n", a->balance);

    sprintf(msg, "Deposited Rs. %.2f\n", amount);
    addHistory(msg);
}


void withdraw(struct Account *a)
{
    float amount;
    char msg[100];

    printf("Enter amount to withdraw: ");
    scanf("%f", &amount);

    if(amount <= 0)
    {
        printf("Invalid amount\n");
    }
    else if(amount > a->balance)
    {
        printf("Insufficient balance\n");
    }
    else
    {
        a->balance = a->balance - amount;

        printf("Please collect your cash\n");
        printf("Remaining balance: Rs. %.2f\n", a->balance);

        sprintf(msg, "Withdrawn Rs. %.2f\n", amount);
        addHistory(msg);
    }
}


void transfer(struct Account *a)
{
    int acc;
    float amount;
    char msg[100];

    printf("Enter receiver account number: ");
    scanf("%d", &acc);

    printf("Enter amount: ");
    scanf("%f", &amount);

    if(acc == a->accno)
    {
        printf("Cannot transfer to same account\n");
    }
    else if(amount <= 0)
    {
        printf("Invalid amount\n");
    }
    else if(amount > a->balance)
    {
        printf("Insufficient balance\n");
    }
    else
    {
        a->balance = a->balance - amount;

        printf("Transfer successful\n");
        printf("Remaining balance: Rs. %.2f\n", a->balance);

        sprintf(msg, "Transferred Rs. %.2f to account %d\n",
                amount, acc);

        addHistory(msg);
    }
}


void changePin(struct Account *a)
{
    int oldpin, newpin;

    printf("Enter old PIN: ");
    scanf("%d", &oldpin);

    if(oldpin != a->pin)
    {
        printf("Wrong PIN\n");
        return;
    }

    printf("Enter new 4 digit PIN: ");
    scanf("%d", &newpin);

    if(newpin >= 1000 && newpin <= 9999)
    {
        a->pin = newpin;
        printf("PIN changed successfully\n");
        addHistory("PIN changed\n");
    }
    else
    {
        printf("PIN should be 4 digits\n");
    }
}


void addHistory(char msg[])
{
    FILE *fp;

    fp = fopen("transactions.txt", "a");

    if(fp == NULL)
    {
        printf("File error\n");
        return;
    }

    fprintf(fp, "%s", msg);

    fclose(fp);
}


void history()
{
    FILE *fp;
    char line[100];

    fp = fopen("transactions.txt", "r");

    if(fp == NULL)
    {
        printf("\nNo transaction history found\n");
        return;
    }

    printf("\n----- Transaction History -----\n");

    while(fgets(line, sizeof(line), fp) != NULL)
    {
        printf("%s", line);
    }

    fclose(fp);
}
