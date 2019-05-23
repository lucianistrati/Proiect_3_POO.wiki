#ifndef CLIENT_H
#define CLIENT_H

#include <bits/stdc++.h>
#include <string>


//ifstream fin ("datebell.in");
//ofstream fout ("bellmanford.out");
using namespace std;

class Client
{
    protected:
    vector <string> v;
    vector <double> cant;
    static vector <pair<double,string> > VanzariTotale;
    int N;
    static map< string,double> Stoc;
    static map <string , pair<double,double> > Prices;
    public:
        void afisare_vanzariTotale();
    void CitireLista();
    double CalculareProfit(int N,vector< string> v);
    void LookUp(string src,double& FinalProfit,double& FinalCost);
    double CalculareProfit(double &a,double &b);
    //void parsare(string str,double &nr);
    void initalizarea_primului_stoc()
    {
        Stoc["VinVarsat rosu sec"]=50;
        Stoc["VinVarsat alb sec"]=50;

        Stoc["Faina 1"]=100;
        Stoc["Faina 2"]=100;
        Stoc["Faina 3"]=100;
        Stoc["Cartofi rosii"]=70;
        Stoc["Cartofi albi"]=85;

        Stoc["Varza"]=100;

        Stoc["Jucarie Lego"]=25;
        Stoc["Jucarie Chess"]=20;
        Stoc["Jucarie Monopoly"]=15;
        Stoc["VinDeSoi Cabernet Sauvignon rosu sec Franta 1960"]=70;
        Stoc["VinDeSoi Cabernet Sauvignon rosu sec Franta 1970"]=70;
        Stoc["VinDeSoi Merlot rosu dulce Franta 1960"]=70;
        Stoc["VinDeSoi Merlot rosu dulce Franta 1970"]=70;
        Stoc["VinDeSoi Sauvignon Blanc alb dulce Franta 1960"]=70;
        Stoc["VinDeSoi Sauvignon Blanc alb dulce Franta 1970"]=70;
        Stoc["VinDeSoi Chardonnay alb dulce Franta 1960"]=70;
        Stoc["VinDeSoi Chardonnay alb dulce Franta 1970"]=70;
        Stoc["Bere La Doza Heineken blonda"]=50;
        Stoc["Bere La Doza Heineken bruna"]=50;
        Stoc["Bere La Doza Timisoreana blonda"]=50;
        Stoc["Bere La Doza Timisoreana bruna"]=50;

    }
    void SetStoc(string s,int nr)
    {
        Stoc[s]=nr;
    }
    int GetStoc(string s)
    {
        return Stoc[s];
    }
    void SetPrice(string s,pair<int,int> nr1)
    {
        Prices[s]=nr1;
    }
    pair<int,int> GetPrice(string s)
    {
        return Prices[s];
    }
    void initalizare_pret()
    {
        Prices["VinVarsat rosu sec"]=make_pair(14,12);
        Prices["VinVarsat alb sec"]=make_pair(13,11);
        Prices["Cartofi rosii"]=make_pair(4,3);
        Prices["Cartofi albi"]=make_pair(3.9,3.6);
        Prices["Varza"]=make_pair(3,2.6);
        Prices["Faina 1"]=make_pair(2.3,1.8);
        Prices["Faina 2"]=make_pair(2.1,1.7);
        Prices["Faina 3"]=make_pair(2.2,1.5);
        Prices["Jucarie Lego"]=make_pair(15,14);
        Prices["Jucarie Chess"]=make_pair(30,27);
        Prices["Jucarie Monopoly"]=make_pair(50,44);
        Prices["VinDeSoi Cabernet Sauvignon rosu sec Franta 1960"]=make_pair(80,69);
        Prices["VinDeSoi Cabernet Sauvignon rosu sec Franta 1970"]=make_pair(81,68);
        Prices["VinDeSoi Merlot rosu dulce Franta 1960"]=make_pair(79,67);
        Prices["VinDeSoi Merlot rosu dulce Franta 1970"]=make_pair(78,67);
        Prices["VinDeSoi Sauvignon Blanc alb dulce Franta 1960"]=make_pair(74,65);
        Prices["VinDeSoi Sauvignon Blanc alb dulce Franta 1970"]=make_pair(76,65);
        Prices["VinDeSoi Chardonnay alb dulce Franta 1960"]=make_pair(73,65);
        Prices["VinDeSoi Chardonnay alb dulce Franta 1970"]=make_pair(72,65);
        Prices["Bere La Doza Heineken blonda"]=make_pair(5,3.4);
        Prices["Bere La Doza Heineken bruna"]=make_pair(5.2,3.6);
        Prices["Bere La Doza Timisoreana blonda"]=make_pair(5.1,3.4);
        Prices["Bere La Doza Timisoreana bruna"]=make_pair(5.4,3.7);
   }
};

 map < string , pair <double,double> > Client::Prices;
 map < string, double > Client::Stoc;
vector < pair <double,string> > Client::VanzariTotale;
class Produs:public Client
{
protected:
    double pret,cost;
public:
  Produs(){ pret=0; cost=0;}
  ~Produs() {}
  friend istream & operator >>(istream & in, Produs &a);
  friend ostream & operator <<(ostream & out,const Produs a);
  Produs operator=(Produs a);
  //void parsare(string str,double &nr);
  void SetPret(double val);
  void SetCost(double val);
  double GetPret();
  double GetCost();
  double CalculProfitPerProdus();
  void Crestere(double procent);
  void Prima_Initializare();
 // friend void LookUp(string src,double& FinalProfit,double& FinalCost);
  //friend void parsare(string str);
  //double CalculareProfit(int N,string v[100]);
};


class ProdusBucata : public Produs
{
protected:
  //  vector <pair<string,double>> Stoc;
    public:

};

class Varza : public ProdusBucata
{
private:
public:
};

class BereLaDoza:public ProdusBucata
{
    private:
    string brand,tip;
   public:
    void SetBrand(string name);
    string GetBrand();
    void SetTip(string name)
    {
        tip=name;
    }
    string GetTip()
    {
        return tip;
    }
    BereLaDoza():brand("Timisoreana"),tip("blonda"){}
    void Actualizare()
    {
        if(tip=="bruna")
            Crestere(0.1);
        if(brand=="Heineken");
            Crestere(0.05);
    }
};
class VinDeSoi:public ProdusBucata
{
private:
    string denumire,tip,tara;
    int AnCulegere;
public:
    void SetDenumire(string name);
    string GetDenumire();
    string GetTip()
    {
        return tip;
    }
    string GetTara()
    {
        return tara;
    }
    int GetAnCulegere()
    {
        return AnCulegere;
    }
    VinDeSoi():denumire("Cabernet Sauvignon"),tip("rosu sec"),tara("Franta"),AnCulegere(1960){}
    void Actualizare()
    {
        if(denumire=="Merlot" && tip=="rosu dulce")
            Crestere(0.15);
        if(denumire=="Sauvignon Blanc" && tip=="alb dulce")
            Crestere(0.10);
        if(denumire=="Chardonnay" && tip=="alb dulce")
            Crestere(0.13);
        if(AnCulegere==1970)
            Crestere(0.1);
    }

};
class Jucarie:public ProdusBucata
{
    private:
    string denumire;
    public:
    void SetDenumire(string name);
    string GetDenumire();
    Jucarie():denumire("Monopoly"){}
    void Actualizare()
    {
        if(denumire=="Chess")
            Crestere(0.2);
        if(denumire=="Monopoly")
            Crestere(0.5);
    }
};

class ProdusVolum:public Produs
{
    protected:
//   map < string,double> Stoc;
   // static int v[50];
    public:
    void initializare_stoc()
    {
        Stoc["Vin Varsat rosu sec"]=50;
        Stoc["Vin Varsat alb sec"]=50;
    }
};
class VinVarsat:public ProdusVolum
{
private:
    string tip;
public:
    void SetTip(string name);
    string GetTip();
    VinVarsat():tip("alb sec"){}
    void Actualizare()
    {
        if(tip=="rosu sec")
            Crestere(0.1);
    }
};
class ProdusGreutate:public Produs
{
   protected:
    //map < string,double > Stoc;
    //static int v[50];
    public:
    void initializare_stoc()
    {
//        Stoc["Vin Varsat rosu sec"]=50;
//        Stoc["Vin Varsat alb sec"]=50;
//        Stoc["Faina 1"]=100;
//        Stoc["Faina 2"]=100;
//        Stoc["Faina 3"]=100;
//        Stoc["Cartofi rosii"]=70;
//        Stoc["Cartofi albi"]=85;
    }
};
class Faina:public ProdusGreutate
{
private:
    int calitate;
public:
    void SetCalitate(int cal);
    int GetCalitate();
};
class Cartofi:public ProdusGreutate
{
private:
    string tip;
public:
    void SetTip(string name);
    string GetTip();
    Cartofi():tip("rosii")
    {
//    tip=tip;
//    Actualizare();
    }
    void Actualizare()
    {
        if(tip=="albi")
            Crestere(0.25);
    }
};

#endif // CLIENT_H
