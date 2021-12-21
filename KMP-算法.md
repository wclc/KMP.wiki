#include<iostream>
#include<cstdio>
#include<cstring>
using namespace std;
int* BuildNext(char* P) {
	int m = strlen(P);
	int j = 0;
	int t = -1;
	int* N = new int[m];
	N[0] = -1;
	while (j<m-1)
	{
		if (0 > t || P[j] == P[t]) {
			N[++j] = ++t;
		}
		else
		{
			t = N[t];
		}
	}
	return N;
}

int KMP(char T[], char P[]) {
	int* Next = BuildNext(P);
	int m = strlen(T);
	int n = strlen(P);
	int i = 0;
	int j = 0;
	while (j<n && i<m)
	{
		if (0>j || T[i]==P[j])
		{
			i++;
			j++;
		}else {
			j = Next[j]; 
		}
	}
	delete Next;
	return i - j;
}




int main() {
	char org[] = "ABABABABABC";
	char str[] = "ABABD";
	int len = strlen(org);
	int index = KMP(org, str);
	if (index==len) {
		cout << "not found" << endl;
	}
	else
	{
		cout << index << endl;
	}
	

}
