#include "Header.h"
//using namespace std;
//ifstream fin ("datebell.in");
//ofstream fout ("bellmanford.out");
//class Client;

void Client::CitireLista()
{
    string str;
    double nr,cantitate;
    int i;
    fin>>N;
    for(i=0;i<N;i++)
    {
        fin>>nr;
        //getline(fin,nr);
        cantitate=nr;
        getline(fin,str);
        //if(Stoc[str]!=0 && Stoc[str]-cantitate>0)
        //{
         // Stoc[str]-=cantitate;
         // cout<<Stoc[str]<<" ";
       // }
        //fin>>str;
        //cout<<nr<<" "<<taux<<"\n";
       // cout<<v[i]<<'\n';
        //fin>>nr;
        //cout<<nr<<'\n';
       // cant.push_back(nr);
     //   parsare(taux,nr);
      //  v.push_back(taux);
       // cant.push_back(nr);
 /*   }
}

void Client::parsare(string str,double &cantitate)
{*/
    //istringstream ss(str);
    string aux1,aux2,aux3,aux4,aux5,aux6,aux7;
    vector<string> t;
    int verif=0,j;
    double ok;
    //ss>>word;
    string auxi;
    //std::string input = str;
    string word; //= input.substr(0, input.find(" "));
    stringstream iss(str);
    iss >> word ;
    //cout<<"\n\n\n-------"<<word<<"----------\n\n\n";
    //std::string type_wine = input.substr(1,input.find(" "));
    if(word=="Varza")
    {
        verif=0;
    }
    if(word=="Bere")
    {
        verif=1;
    }
    if(word=="Faina")
    {
        verif=2;
    }
    if(word=="VinVarsat")
    {
        verif=3;
    }
    if(word=="VinDeSoi")
    {
        verif=4;
    }
    if(word=="Cartofi")
    {
        verif=5;
    }
    if(word=="Jucarie")
    {
        verif=6;
    }
  //  cout<<verif<<" ";
   // cout<<str<<" "<<Stoc[str]<<" ";
    //cout<<cantitate<<" \n";

    switch(verif)
    {
    case 0://Varza
        {
        if(Stoc.find(str)==Stoc.end())
        {
           // cout<<"\n\nMARCOO\n\n";
        Varza b;
        auxi="Varza";
        //cout<<auxi<<" ";
        //cout<<Stoc[auxi]<<" "<<Prices[auxi].first<<"\n";
        str=auxi;
        //cout<<str<<" "<<Stoc[str]<<"\n";
        }
        if(Stoc[str]!=0 && Stoc[str]-cantitate>0)
        {
          Stoc[str]-=cantitate;
         // cout<<Stoc[str]<<" ";
        }
        else
        {
            fout<<"Nu avem suficienta cantitate din produsul "<<str<<"\n";
        }
        }
    case 1://Bere
        {

        if(Stoc.find(str)==Stoc.end())
        {
           // cout<<"\n\nMARCOO\n\n";
        BereLaDoza b;
        auxi="Bere La Doza ";
        auxi+=b.GetBrand();
        auxi+=" ";
        auxi+=b.GetTip();
        //cout<<auxi<<" ";
        //cout<<Stoc[auxi]<<" "<<Prices[auxi].first<<"\n";
        str=auxi;
        //cout<<str<<" "<<Stoc[str]<<"\n";
        }
        if(Stoc[str]!=0 && Stoc[str]-cantitate>0)
        {
          Stoc[str]-=cantitate;
          //cout<<Stoc[str]<<" ";
        }
        else
        {
          fout<<"Nu avem suficienta cantitate din produsul "<<str<<"\n";
        }
        }
    case 2://Faina
        {

        if(Stoc.find(str)==Stoc.end())
        {
        Faina b;
        //cout<<str<<" ";
        auxi="Faina ";
        if(b.GetCalitate()==1)
        {
            auxi+="1";
        }else if(b.GetCalitate()==2)
        {
            auxi+="2";
        }
        else
        {
            auxi+="3";
        }
        //cout<<auxi<<" ";
        //cout<<Stoc[auxi]<<" "<<Prices[auxi].first<<"\n";
        str=auxi;
        //cout<<str<<" "<<Stoc[str]<<"\n";
        }
        //cout<<str<<' ';
        if(Stoc[str]!=0 && Stoc[str]-cantitate>0)
        {
          Stoc[str]-=cantitate;
          //cout<<Stoc[str]<<" ";
        }
        else
        {
          fout<<"Nu avem suficienta cantitate din produsul "<<str<<"\n";
        }
        }

    case 3://VinVarsat
    {

        if(Stoc.find(str)==Stoc.end())
        {
        VinVarsat b;

        //cout<<str<<" ";
        auxi="VinVarsat";
        auxi+=" ";
        //cout<<b.GetTip();
        auxi+=b.GetTip();
        //cout<<auxi<<" ";
        //cout<<Stoc[auxi]<<" "<<Prices[auxi].first<<"\n";
        str=auxi;
        //cout<<str<<" "<<Stoc[str]<<"\n";
        }
        //cout<<str<<' ';
        if(Stoc[str]!=0 && Stoc[str]-cantitate>0)
        {
          Stoc[str]-=cantitate;
          //cout<<Stoc[str]<<" ";
        }
        else
        {
            fout<<"Nu avem suficienta cantitate din produsul "<<str<<"\n";
        }
    }
    case 4:  //Vin De Soi
    {

        if(Stoc.find(str)==Stoc.end())
        {
        VinDeSoi b;
        //cout<<str<<" ";
        auxi="VinDeSoi";
        auxi+=" ";
        auxi+=b.GetDenumire();
        auxi+=" ";
        auxi+=b.GetTip();
        auxi+=" ";
        auxi+=b.GetTara();
        auxi+=" ";
        if(b.GetAnCulegere()==1960)
         {auxi+="1960";}
            else
        {auxi+="1970";}
        //cout<<auxi<<" ";
        //cout<<Stoc[auxi]<<" "<<Prices[auxi].first<<"\n";
        str=auxi;
        //str="Vin De Soi Cabernet Sauvignon rosu sec Franta 1970";
        //cout<<"\n\n\n\n"<<str<<" "<<Stoc[str]<<"\n";
        }
        //cout<<str<<' ';
        if(Stoc[str]!=0 && Stoc[str]-cantitate>0)
        {
          Stoc[str]-=cantitate;
          //cout<<Stoc[str]<<" ";
        }
        else
        {
          fout<<"Nu avem suficienta cantitate din produsul "<<str<<"\n";
        }
    }
    case 5://Cartofi
        {


        if(Stoc.find(str)==Stoc.end())
        {
        Cartofi b;

        //cout<<str<<" ";
        auxi="Cartofi ";
        //cout<<b.GetTip();
        auxi+=b.GetTip();
        //cout<<auxi<<" ";
        //cout<<Stoc[auxi]<<" "<<Prices[auxi].first<<"\n";
        str=auxi;
        //cout<<str<<" "<<Stoc[str]<<"\n";
        }
        //cout<<str<<' ';
        if(Stoc[str]!=0 && Stoc[str]-cantitate>0)
        {
          Stoc[str]-=cantitate;
          //cout<<Stoc[str]<<" ";
        }
        else
        {
          fout<<"Nu avem suficienta cantitate din produsul "<<str<<"\n";
        }
        }
   case 6://Jucarie
    {
        if( Stoc[str]-cantitate>0)
        {
          Stoc[str]-=cantitate;
        }
         // cout<<Stoc[str]<<" ";

        if(Stoc.find(str)==Stoc.end())
        {
        Jucarie b;
        //cout<<str<<" ";
        auxi="Jucarie ";
        //cout<<b.GetDenumire();
        auxi+=b.GetDenumire();
        //cout<<auxi<<" ";
        //cout<<Stoc[auxi]<<" "<<Prices[auxi].first<<"\n";
        str=auxi;
        //cout<<str<<" "<<Stoc[str]<<"\n";
        }
         if(Stoc[str]!=0 && Stoc[str]-cantitate>0)
        {
           // if(ter==0)
          Stoc[str]-=cantitate;
          //cout<<Stoc[str]<<" ";
        }
    }

    //cout<<Stoc[auxi]<<"\n\n\n";
    v.push_back(str);
    cant.push_back(cantitate);
    //cout<<str<<" & "<<cantitate<<"\n";
}
}
}
void Client::LookUp(string src,double& FinalProfit,double& FinalCost)
{
    FinalProfit=Prices[src].first;
    FinalCost=Prices[src].second;
}
double Client::CalculareProfit(double &a,double &b)
{
    int i;
    double FinalProfit=0,FinalCost=0,SProfit=0,SCost=0;
    for(i=0;i<N;i++)
    {
      //  cout<<v[i]<<" "<<cant[i]<<"\n";
        VanzariTotale.push_back(make_pair(cant[i],v[i]));
        //cout<<N<<' ';
        FinalCost=0;
        FinalProfit=0;
        LookUp(v[i],FinalProfit,FinalCost);
        FinalProfit*=cant[i];
        FinalCost*=cant[i];
        SProfit+=FinalProfit;
        SCost+=FinalCost;
    }
    a=SProfit;
    b=SCost;
    return (SProfit-SCost);
}
void Produs::Crestere(double procent)
{
    pret-=pret*procent;
    cost-=cost*procent;
}

//primul element din map este pretul
//al doilea element din map este costul
void Produs::Prima_Initializare()
{
    Produs a[7];
    int n,i;
    //fin>>n;
    for(i=0;i<=n-1;i++)
    {
        Produs b;
        //fin>>a[i];
        //fout<<a[i]<<" ";
    }
    Prices["Varza"]=make_pair(a[0].pret,a[0].cost);
    Prices["Bere La Doza"]=make_pair(a[1].pret,a[1].cost);
    Prices["Vin De Soi"]=make_pair(a[2].pret,a[2].cost);
    Prices["Vin Varsat"]=make_pair(a[3].pret,a[3].cost);
    Prices["Faina"]=make_pair(a[4].pret,a[4].cost);
    Prices["Cartofi"]=make_pair(a[5].pret,a[5].cost);
}
istream & operator >>(istream & in, Produs &a)
{
  in>>a.pret>>a.cost;
  return in;
}
ostream & operator <<(ostream & out,const Produs a)
{
  out<<a.pret<<"  "<<a.cost<<"\n";
  return out;
}
Produs Produs::operator=(Produs a)
{
    pret=a.pret;
    cost=a.cost;
    return (*this);
}
void Produs::SetPret(double val)
{
    pret=val;
}
void Produs::SetCost(double val)
{
    cost=val;
}
double Produs::GetPret()
{
    return pret;
}
double Produs::GetCost()
{
    return cost;
}
double Produs::CalculProfitPerProdus()
{
    return (pret-cost);
}
void BereLaDoza::SetBrand(string name)
{
    brand=name;
}
string BereLaDoza::GetBrand()
{
    return brand;
}
void VinDeSoi::SetDenumire(string name)
{
    denumire=name;
}
string VinDeSoi::GetDenumire()
{
    return denumire;
}
void Jucarie::SetDenumire(string name)
{
    denumire=name;
}
string Jucarie::GetDenumire()
{
    return denumire;
}
void VinVarsat::SetTip(string name)
{
    tip=name;
}
string VinVarsat::GetTip()
{
    return tip;
}
void Faina::SetCalitate(int cal)
{
    calitate=cal;
}
int Faina::GetCalitate()
{
    return calitate;
}
void Cartofi::SetTip(string name)
{
    tip=name;
}
string Cartofi::GetTip()
{
    return tip;
}
void Client::afisare_vanzariTotale()
{
    int i;
    for(i=0;i<VanzariTotale.size();i++)
   {
       fout<<VanzariTotale[i].first<<" "<<VanzariTotale[i].second<<'\n';
   }
}
int main()
{
    //Produs demo;
    //demo.Prima_Initializare();
    Client t[50];
    t[1].initalizarea_primului_stoc();
    t[1].initalizare_pret();
    int NrClienti,i;
    double Incasari=0,Profit=0,Cost=0;
    fin>>NrClienti;
    for(i=1;i<=NrClienti;i++)
    {
        t[i].CitireLista();
        double a,b;
        Profit+=t[i].CalculareProfit(a,b);
        Incasari+=a;
        Cost+=b;
    }
   fout<<"S-au incasat "<<Incasari<<" din care profit "<<Profit<<" si cost de productie "<<Cost<<"\n";
   t[1].afisare_vanzariTotale();
    return 0;;
}
